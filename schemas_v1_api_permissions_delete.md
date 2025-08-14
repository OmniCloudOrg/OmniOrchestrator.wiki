# delete (src/schemas/v1/api/permissions)

Path: `src/schemas/v1/api/permissions/delete.rs`

## Table of Contents

* [async fn delete_permission](#async-fn-delete_permission)

## Public Items

### async fn delete_permission

#### Definition

```rust
pub async fn delete_permission(
    pool: &State<sqlx::Pool<MySql>>,
    id: i64,
) -> (rocket::http::Status, String) {
    // ... function body
}
```

