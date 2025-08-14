# get (src/schemas/v1/api/permissions)

Path: `src/schemas/v1/api/permissions/get.rs`

## Table of Contents

* [async fn get_permission_by_id](#async-fn-get_permission_by_id)

## Public Items

### async fn get_permission_by_id

#### Definition

```rust
pub async fn get_permission_by_id(
    pool: &State<sqlx::Pool<MySql>>,
    id: i64,
) -> Json<Permission> {
    // ... function body
}
```

