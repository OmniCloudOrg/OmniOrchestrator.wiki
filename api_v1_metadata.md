# metadata (src/api/v1)

Path: `src/api/v1/metadata.rs`

## Table of Contents

* [async fn get_meta_value](#get_meta_value)
* [async fn set_meta_value](#set_meta_value)

## Public Items

## All Public Items

### async fn get_meta_value

```rust
pub async fn get_meta_value(
    pool: &State<sqlx::Pool<MySql>>,
    key: String,
) -> (rocket::http::Status, String) {
    // ... implementation
}
```

### async fn set_meta_value

```rust
pub async fn set_meta_value(
    pool: &State<sqlx::Pool<MySql>>,
    key: String,
    value: String,
) -> (rocket::http::Status, String) {
    // ... implementation
}
```

