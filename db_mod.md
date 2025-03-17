# mod (src/db)

Path: `src/db/mod.rs`

## Table of Contents

* [mod utils](#mod-utils)
* [mod v1](#mod-v1)
* [async fn init_schema](#async-fn-init_schema)
* [async fn sample_data](#async-fn-sample_data)

## Public Items

### mod utils

#### Definition

```rust
pub mod utils;
```

### mod v1

#### Definition

```rust
pub mod v1;
```

### async fn init_schema

#### Definition

```rust
pub async fn init_schema(version: i64, pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> {
    println!("Initializing schema version {}", version);
```

### async fn sample_data

#### Definition

```rust
pub async fn sample_data(pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> {
    let mut conn = pool.acquire().await?;
```

