# Schema Draft | Relational Schema Studio

A desktop modeling tool for turning a small relational design into a readable entity diagram and executable SQL. It is intended for the stage before a database migration is written, when relationships and identifiers are still being negotiated. The textual model remains the source of truth; the diagram is an interactive projection of that model.

![Schema Draft with a four-table order model](docs/media/screenshot.png)

## Design workflow

Run `run.bat` on Windows or `sh run.sh` on Linux with Java 17 or newer. No database connection, Maven or external library is required. The included JAR is compiled for Java 17. To build from source, use `build.bat` or `sh build.sh`.

Edit the model on the left and click **Atualizar diagrama**. Move tables on the canvas to investigate dependencies, select PostgreSQL or SQLite and export the generated SQL. The editable model can be saved in a `.schema` file. Model and SQL export require a new filename rather than overwriting existing files.

```text
table customers
  id INTEGER PK
  name VARCHAR(120) NN
end

table orders
  id INTEGER PK
  customer_id INTEGER NN
end

ref orders.customer_id -> customers.id
```

`PK` identifies the primary key and implies non-nullability in the model; `NN` requires a non-null field. A `ref` statement names the foreign-key field and its referenced primary key. Supported types include INTEGER, BIGINT, TEXT, BOOLEAN, DATE, TIMESTAMP, REAL, VARCHAR(n) and DECIMAL(p,s). Names are normalized to lowercase and must be simple ASCII identifiers. Comments start with `#`.

## Data model and validation

`Engine.parse` reads declarations into an insertion-ordered map of tables. Fields and foreign-key edges become immutable records in the resulting schema. The parser checks duplicate tables, duplicate columns, unknown fields, supported types, duplicate relations, precision/scale and foreign-key type compatibility. A foreign key must point to the primary key of the referenced table. This intentionally small grammar is not a general SQL parser.

```java
record Field(String name, String type, boolean pk, boolean required) {}
record Table(String name, List<Field> fields) {}
record Ref(String from, String field, String to, String target) {}
record Schema(List<Table> tables, List<Ref> refs) {}
```

The canvas renders each table as a node and each relationship as an edge connecting the appropriate field rows. Positions are editable during the session. They are not persisted in `.schema` files. The model and relationship list are independent of the rendering state.

## SQL generation

For PostgreSQL, the exporter creates all tables first, then emits `ALTER TABLE ... ADD FOREIGN KEY` statements. This avoids requiring a topological sort and supports circular foreign-key declarations in schema creation. SQLite receives inline foreign-key constraints and `PRAGMA foreign_keys = ON` before the transaction. Identifiers are quoted. The application never executes the generated SQL on a database selected by the user.

SQLite's type-affinity semantics differ from PostgreSQL. In particular, lengths and DECIMAL scale are not enforced in the same way. Inspect the generated DDL before using it in production.

## Code structure

| File | Responsibility |
| :--- | :--- |
| `Engine.java` | Grammar, immutable records, validation and dialect-specific DDL |
| `Main.java` | Model editor, diagram interaction, SQL preview and export |
| `Style.java` | Shared Swing presentation and file dialogs |
| `dist/app.jar` | Java 17 executable |

For T tables, F fields and R references, basic parsing walks the declarations once. The current duplicate-field and reference lookups scan field lists, so validation can cost O(F² + R·F) in a pessimistic bound. The model caps the input at 40 tables and 40 fields per table. Rendering traverses nodes, fields and relations; it also performs linear table lookup per edge. This is appropriate for small schema sketches rather than large enterprise catalogs.

## Verification and limits

The default four-table, three-relation model was parsed and its SQLite DDL executed in an in-memory database. A valid order insert succeeded and a missing customer reference was rejected. Invalid references and incompatible field types were also rejected before export. PostgreSQL output was generated but was not executed against a live PostgreSQL instance. The interface was captured on Linux. Windows execution remains unverified.

No composite primary keys, indexes, unique constraints, default values, database introspection, migrations or automatic schema diff are implemented. Diagram layout is manually adjustable; it does not attempt optimal edge routing. Useful further reading: [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html), [SQLite foreign keys](https://www.sqlite.org/foreignkeys.html).
