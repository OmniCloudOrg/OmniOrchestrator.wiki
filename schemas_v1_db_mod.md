# mod (src/schemas/v1/db)

Path: `src/schemas/v1/db/mod.rs`

## Table of Contents

* [mod queries](#mod-queries)
* [mod tables](#mod-tables)
* [mod utils](#mod-utils)
* [async fn init_schema](#async-fn-init_schema)
* [async fn sample_data](#async-fn-sample_data)

## Public Items

### mod queries

#### Definition

```rust
pub mod queries;
```

### mod tables

#### Definition

```rust
pub mod tables;
```

### mod utils

#### Definition

```rust
pub  mod utils;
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

