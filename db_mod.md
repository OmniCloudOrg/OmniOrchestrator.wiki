# mod (src/db)

Path: `src/db/mod.rs`

## Public Items

* `pub mod utils;`
* `pub mod v1;`
* `pub use v1::tables;`
* `pub async fn init_schema`
* `pub async fn sample_data`

## Public API Reference

### pub mod utils;

```rust
pub mod utils;
```

### pub mod v1;

```rust
pub mod v1;
```

### pub use v1::tables;

```rust
pub use v1::tables;
```

### async fn init_schema(version: i64, pool: &sqlx::Po...

```rust
pub async fn init_schema(version: i64, pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> {
    println!("Initializing schema version {}", version);
```

### async fn sample_data(pool: &sqlx::Pool<MySql>) -> ...

```rust
pub async fn sample_data(pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> {
    let mut conn = pool.acquire().await?;
```

