# create (src/schemas/v1/api/permissions)

Path: `src/schemas/v1/api/permissions/create.rs`

## Table of Contents

* [async fn create_permission](#async-fn-create_permission)

## Public Items

### async fn create_permission

#### Definition

```rust
pub async fn create_permission(
    pool: &State<sqlx::Pool<MySql>>,
    permission: Json<Permission>,
) -> Json<Permission> {
    // ... function body
}
```

