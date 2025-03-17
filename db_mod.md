# mod (src/db)

Path: `src/db/mod.rs`

## Table of Contents

* [async fn init_schema](#init_schema)
* [async fn sample_data](#sample_data)

## Public Items

### async fn init_schema

```rust
pub async fn init_schema(version: i64, pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> {
    // ... implementation
}
```

### async fn sample_data

```rust
pub async fn sample_data(pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> {
    // ... implementation
}
```

