# valk-mysql

A pure-Valk client for MySQL and MariaDB (protocol v10) with no OS-package dependencies.

Requires Valk 0.10.0 or newer.

API documentation: [docs/api.md](docs/api.md), [docs/api-full.md](docs/api-full.md).

## Install

```
vman install github.com/0xlorenz/valk-mysql
```

## Simple API

```valk
use mysql

let db = mysql.connect("127.0.0.1", "user", "password", "dbname", 3306) ! panic("Failed to connect: %{E.message}")
defer db.close()

// Write statements with named parameters
let changed = db.exec("UPDATE users SET name = :name WHERE id = :id", .{ "name" => "Ada", "id" => 1 }) ! panic("Error: %{E.message}")
println("changed: %{changed}, last id: %{db.last_inserted_id}")

// Stage bindings before running a query
db.bind("name", "Grace")
db.query("UPDATE users SET name = :name WHERE id = :id", .{ "id" => 2 }) ! panic("Error: %{E.message}")

// Positional parameters and IN (:ids) array expansion
db.bindv("Ada")
db.bindv(10)
db.query("UPDATE users SET name = ? WHERE id = ?") ! panic("Error: %{E.message}")

db.query("SELECT id, name FROM users WHERE id IN (:ids)", .{ "ids" => Array[uint]{ 1, 2, 3 } }) ! panic("Error: %{E.message}")

// Fetch row-by-row into a reusable Map
let row : Map[mysql.Value] = .{}
while db.fetch_row(row) ! panic("Error: %{E.message}") {
    println("name: " + (row["name"] ?? "/"))
}

// Fetch all rows, a single row, or a single scalar cell
db.query("SELECT * FROM users WHERE id > :id", .{ "id" => 10 }) ! panic("Error: %{E.message}")
let users = db.fetch_all() ! panic("Error: %{E.message}")

db.query("SELECT * FROM users WHERE id = :id", .{ "id" => 1 }) ! panic("Error: %{E.message}")
let first = db.fetch_one() ! panic("Error: %{E.message}")

db.query("SELECT COUNT(*) FROM users") ! panic("Error: %{E.message}")
let total = db.fetch_scalar() ! panic("Error: %{E.message}")
```

### Values & types

`Value` supports `NULL`, signed `int`, unsigned 64-bit `uint` (`BIGINT UNSIGNED`), `float`/`DOUBLE`,
text strings (`VARCHAR`, `TEXT`, `DECIMAL`/`NEWDECIMAL`, `DATE`/`DATETIME`/`TIMESTAMP`/`TIME`,
`JSON`, `ENUM`, `SET`), and raw binary bytes (`BLOB`/`BINARY`/`VARBINARY`/`BIT`, preserving
embedded NUL bytes):

- Constructors: `Value.null()`, `Value.of_int(v)`, `Value.of_uint(v)`, `Value.of_float(v)`, `Value.of_string(v)`, `Value.of_bool(v)`, `Value.bytes(local &[u8])`, or `mysql.convert(v)`
- Predicates: `is_null()`, `is_int()`, `is_uint()`, `is_float()`, `is_string()`, `is_bytes()`, `is_array()`
- Accessors: `to_int()`, `to_uint()`, `to_float()`, `to_bool()`, `to_string()`, `to_bytes()`, `to_json()`, plus `*_or_null()` variants

## Prepared statements

`prepare` parses a statement on the server once; running it then only sends the values, and its
rows come back in the binary protocol. Values go in by name, and the rows are read from the
connection as after `query`:

```valk
let find = db.prepare("SELECT id, name FROM users WHERE age > :age") ! panic("%{E.message}")
defer find.close()

find.query(.{ "age" => 18 }) ! panic("%{E.message}")
let users = db.fetch_all() ! panic("%{E.message}")

let insert = db.prepare("INSERT INTO users (name) VALUES (:name)") ! panic("%{E.message}")
defer insert.close()
let changed = insert.run(.{ "name" => "Ada" }) ! panic("%{E.message}")
println("new id: %{db.last_inserted_id}")
```

Every name needs a value, and a list cannot be bound. `close` releases the statement on the
server; closing the connection releases them all.

Against a local MariaDB 13 on one connection (`bench/`), per second:

| | `query` | prepared |
| --- | --- | --- |
| select one row by id | 37,900 | 47,600 |
| insert one row, in a transaction | 46,200 | 52,100 |

## High-performance API

For hot paths and large result sets, `valk-mysql` provides a safe, bounds-checked companion API
that avoids `Map` hashing and per-column heap allocations:

- **Zero-copy `RowView`**: `con.fetch_row_view()` scans directly over the connection's receive
  buffer without allocating `Map[Value]`, `Value`, or `String` wrappers for numeric/byte columns.
  Views are tracked by query/row serial and throw safely if accessed after advancing the connection.
- **Positional rows**: `con.fetch_row_values(out)` populates a reusable `Array[Value]` without `Map` hashing.
- **Positional prepared statements & reusable bind slots**: `con.prepare_positional("... ? ...")`
  with `query_args` / `run_args` (`local &[Value]`) or zero-allocation slots (`bind_int`, `bind_uint`,
  `bind_float`, `bind_bool`, `bind_string`, `bind_bytes`, `bind_null`, `reset_binds`) + `query_bound` / `run_bound`.
- **Streaming large BLOB/TEXT parameters**: `stmt.send_long_data(param_index, reader)` and
  `stmt.send_long_data_chunk(param_index, chunk)` stream data via `COM_STMT_SEND_LONG_DATA` without
  buffering the entire payload in memory first.

```valk
let find = db.prepare_positional("SELECT id, name, balance FROM users WHERE org_id = ?") ! panic("%{E.message}")
defer find.close()

find.bind_int(0, 42) ! panic("%{E.message}")
find.query_bound() ! panic("%{E.message}")

while true {
    let row = db.fetch_row_view() ! panic("%{E.message}")
    if !isset(row) : break
    let id = row.get_int(0) ! panic("%{E.message}")
    let name = row.get_bytes(1) ! panic("%{E.message}") // zero-copy &[u8]
    let balance = row.get_float(2) ! panic("%{E.message}")
}
```

## Connection options, timeouts & DSN URLs

Use `connect_options` or `connect_url` (powered by `parse_url`) to configure timeouts, charset,
TLS, and safety limits (`max_packet_size`, `max_cached_statements`, `multi_statements`, `found_rows`):

```valk
let db = mysql.connect_options(mysql.ConnectOptions {
    host: "127.0.0.1"
    port: 3306
    user: "app"
    password: "secret"
    db: "mydb"
    connect_timeout_ms: 5000
    read_timeout_ms: 30000
    write_timeout_ms: 30000
    charset: mysql.charset_id("utf8mb4") ! panic("%{E.message}")
    multi_statements: false   // SQLi defense-in-depth when stacked queries aren't needed
    found_rows: true          // report matched rows instead of changed rows
    max_packet_size: 64 * 1024 * 1024
    max_cached_statements: 128
}) ! panic("%{E.message}")

// Or via URL:
let db2 = mysql.connect_url("mysql://app:secret@127.0.0.1:3306/mydb?ssl-mode=require&read_timeout_ms=15000&multi_statements=false") ! panic("%{E.message}")

// Adjust timeouts on a live connection:
db.set_timeouts(10000, 10000)
```

## Transactions, multi-resultsets & protocol commands

```valk
// Transactions
db.transaction(fn(c: mysql.Connection) !mysql.Error {
    c.exec("INSERT INTO accounts (id, balance) VALUES (1, 100)") !>
    c.exec("UPDATE accounts SET balance = balance - 10 WHERE id = 1") !>
}) ! panic("%{E.message}")
// Or manually: db.begin(), db.commit(), db.rollback(), db.in_transaction

// Explicit multi-resultset boundaries (stacked queries / CALL procedures)
db.query("SELECT 1 AS a; SELECT 2 AS b") ! panic("%{E.message}")
let first_set = db.fetch_all() ! panic("%{E.message}")
if db.has_more_results() && (db.next_result() ! panic("%{E.message}")) {
    let second_set = db.fetch_all() ! panic("%{E.message}")
}

// Connection lifecycle & metadata
if db.ping() {
    println("Connected to MySQL %{db.server_version} (id=%{db.connection_id})")
}
db.select_db("other_db") ! panic("%{E.message}")
db.reset_connection() ! panic("%{E.message}") // COM_RESET_CONNECTION for pooling
```

## Authentication & TLS

Supports `mysql_native_password`, `caching_sha2_password` (fast auth, TLS/Unix plaintext, and
RSA-OAEP fallback), and `sha256_password` (TLS/Unix plaintext and RSA-OAEP), including empty
passwords and auth-switch flows.

Over TCP, the connection uses TLS whenever the server offers it, without checking the server's
certificate: a MySQL server makes a self-signed one of its own, which nothing could vouch for.
To check it, give the CA that signed the server certificate:

```valk
let db = mysql.connect_with("db.example.com", "user", "password", "app", 3306, mysql.SslOptions {
    mode: mysql.SslMode.verify_full
    ca_file: "/etc/mysql/ca.pem"
}) ! panic("%{E.message}")
```

`SslMode.require` refuses a server without TLS, `SslMode.disable` never uses it, and
`certificate_file` / `private_key_file` send a client certificate to an account that requires
one. `db.ssl_enabled()` tells whether the connection runs over TLS.

## Unix domain sockets

Pass a socket path starting with `/` as the `host` of `connect`, or call `connect_unix`:

```valk
let db = mysql.connect_unix("/var/run/mysqld/mysqld.sock", "user", "password", "app") ! panic("%{E.message}")
// or:
let db = mysql.connect("/var/run/mysqld/mysqld.sock", "user", "password", "app") ! panic("%{E.message}")
```

`SslMode.prefer` skips TLS over Unix domain sockets.

## Error handling

Every fallible operation throws `mysql.Error`:

- `.connect(message)` — socket or TLS setup failed
- `.handshake(message)` — authentication failed
- `.unsupported(message)` — unsupported server protocol/auth capability
- `.error(message, error_code, sqlstate)` — server or protocol error

Inspect errors with `E.message`, `E.error_code` (e.g. `1062` for duplicate key, or `0`), and
`E.sqlstate` (e.g. `"23000"`, or `""`).

## With valk-sql

`mysql.database(con)` turns a connection into a `sql.Db` of the
[valk-sql](https://github.com/0xlorenz/valk-sql) package, which gives every database the same
API: a query builder, migrations, connection pools, and rows read into your own classes. The
same program then runs on another database by opening it with that driver instead.

```valk
use sql
use mysql

let db = mysql.database(mysql.connect("127.0.0.1", "user", "password", "app", 3306) ! panic("%{E.message}"))
db.exec("INSERT INTO users (name, age) VALUES (:name, :age)", .{ "name" => "Ada", "age" => 36 }) ! panic("%{E.message}")
let rows = db.all("SELECT * FROM users WHERE age > :age", .{ "age" => 18 }) ! panic("%{E.message}")
```

The connection's own API stays available next to it.

## Development

`make server` starts a MySQL in docker on port 3306 with the user the tests use, and
`make server-down` removes it again; a machine that already runs MySQL there needs neither.

`make deps` fetches the `valk-sql` package the `database()` adapter needs; the tests build
against it from `vendor/`.

`make test` runs the integration tests against MySQL/MariaDB at `127.0.0.1:3306`
with user `test` and password `root`. The tests create and use `valk_mysql_tests`.
`make lint` runs the compiler linter with warnings denied, `make docs` regenerates
`docs/api.md` and `docs/api-full.md`, `make example` builds and runs the local example,
and `valk build ./bench --run` runs the benchmark. Override the compiler with
`make vc=/path/to/valk test`.
