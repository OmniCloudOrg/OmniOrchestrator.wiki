# list (src/schemas/v1/api/permissions)

Path: `src/schemas/v1/api/permissions/list.rs`

## Table of Contents

* [async fn list_permission](#async-fn-list_permission)

## Public Items

### async fn list_permission

#### Definition

```rust
pub async fn list_permission(pool: &State<sqlx::Pool<MySql>>) -> Json<Vec<Permission>> {
    let permissions = db::permission::list_permissions(pool).await.unwrap();
```

