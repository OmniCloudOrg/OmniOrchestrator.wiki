# setup_schema (src/initialization)

Path: `src/initialization/setup_schema.rs`

## Table of Contents

* [async fn setup_schema](#async-fn-setup_schema)

## Public Items

### async fn setup_schema

#### Definition

```rust
pub async fn setup_schema(
    clickhouse_client: &clickhouse::Client,
    pool: &sqlx::Pool<sqlx::MySql>
) -> Result<()> {
    // ... function body
}
```

#### Documentation

Loads and initializes the ClickHouse schema from SQL files.  - Retrieves the current schema version from the MySQL metadata table. - Constructs the path to the schema file based on the version. - Initializes the ClickHouse schema by executing the SQL file. - Panics if schema initialization fails. 

##### Arguments

* `clickhouse_client` - Reference to the ClickHouse client.
* `pool` - Reference to the MySQL connection pool.
##### Errors

Returns an error if schema loading or initialization fails.

