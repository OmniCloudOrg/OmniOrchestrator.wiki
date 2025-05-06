# permissions (src/schemas/v1/api)

Path: `src/schemas/v1/api/permissions.rs`

## Table of Contents

* [async fn get_permission_by_id](#async-fn-get_permission_by_id)
* [async fn list_permission](#async-fn-list_permission)
* [async fn create_permission](#async-fn-create_permission)
* [async fn delete_permission](#async-fn-delete_permission)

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

### async fn list_permission

#### Definition

```rust
pub async fn list_permission(pool: &State<sqlx::Pool<MySql>>) -> Json<Vec<Permission>> {
    let permissions = db::permission::list_permissions(pool).await.unwrap();
```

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

