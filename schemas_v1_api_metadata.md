# metadata (src/schemas/v1/api)

Path: `src/schemas/v1/api/metadata.rs`

## Table of Contents

* [async fn get_meta_value](#async-fn-get_meta_value)
* [async fn set_meta_value](#async-fn-set_meta_value)

## Public Items

### async fn get_meta_value

#### Definition

```rust
pub async fn get_meta_value(
    pool: &State<sqlx::Pool<MySql>>,
    key: String,
) -> (rocket::http::Status, String) {
    // ... function body
}
```

### async fn set_meta_value

#### Definition

```rust
pub async fn set_meta_value(
    pool: &State<sqlx::Pool<MySql>>,
    key: String,
    value: String,
) -> (rocket::http::Status, String) {
    // ... function body
}
```

