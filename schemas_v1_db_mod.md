# mod (src/schemas/v1/db)

Path: `src/schemas/v1/db/mod.rs`

## Table of Contents

* [mod utils](#mod-utils)
* [mod queries](#mod-queries)
* [async fn init_deployment_schema](#async-fn-init_deployment_schema)
* [async fn init_platform_schema](#async-fn-init_platform_schema)
* [async fn sample_deployment_data](#async-fn-sample_deployment_data)
* [async fn sample_platform_data](#async-fn-sample_platform_data)

## Public Items

### mod utils

#### Definition

```rust
pub mod utils;
```

### mod queries

#### Definition

```rust
pub mod queries;
```

### async fn init_deployment_schema

#### Definition

```rust
pub async fn init_deployment_schema(version: i64, pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> {
    println!("Initializing schema version {}", version);
```

### async fn init_platform_schema

#### Definition

```rust
pub async fn init_platform_schema(
    platform_name: &str,
    platform_id: i64,
    version: i64,
    db_manager: &crate::db_manager::DatabaseManager,
) -> Result<(), sqlx::Error> {
    // ... function body
}
```

### async fn sample_deployment_data

#### Definition

```rust
pub async fn sample_deployment_data(pool: &sqlx::Pool<MySql>, version: i64) -> Result<(), sqlx::Error> {
    let mut conn = pool.acquire().await?;
```

### async fn sample_platform_data

#### Definition

```rust
pub async fn sample_platform_data(pool: &sqlx::Pool<MySql>, version: i64) -> Result<(), sqlx::Error> {
    let mut conn = pool.acquire().await?;
```

