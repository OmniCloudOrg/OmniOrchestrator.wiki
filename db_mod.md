# mod (src/db)

Path: `src/db/mod.rs`

## Table of Contents

* [mod utils](#utils)
* [mod v1](#v1)
* [use v1](#v1)
* [async fn init_schema](#init_schema)
* [async fn sample_data](#sample_data)

## Public Items

## All Public Items

### mod utils

```rust
pub mod utils;
```

### mod v1

```rust
pub mod v1;
```

### use v1

```rust
pub use v1::tables;
```

### async fn init_schema

```rust
pub async fn init_schema(version: i64, pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> {
    println!("Initializing schema version {}", version);
    // ... implementation
}
```

### async fn sample_data

```rust
pub async fn sample_data(pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> {
    let mut conn = pool.acquire().await?;
```

