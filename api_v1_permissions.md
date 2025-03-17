# permissions (src/api/v1)

Path: `src/api/v1/permissions.rs`

## Table of Contents

* [async fn get_permission_by_id](#get_permission_by_id)
* [async fn list_permission](#list_permission)
* [async fn create_permission](#create_permission)
* [async fn delete_permission](#delete_permission)

## Public Items

## All Public Items

### async fn get_permission_by_id

```rust
pub async fn get_permission_by_id(
    pool: &State<sqlx::Pool<MySql>>,
    id: i64,
) -> Json<tables::Permission> {
    // ... implementation
}
```

### async fn list_permission

```rust
pub async fn list_permission(pool: &State<sqlx::Pool<MySql>>) -> Json<Vec<tables::Permission>> {
    let permissions = db::permission::list_permissions(pool).await.unwrap();
```

### async fn create_permission

```rust
pub async fn create_permission(
    pool: &State<sqlx::Pool<MySql>>,
    permission: Json<tables::Permission>,
) -> Json<tables::Permission> {
    // ... implementation
}
```

### async fn delete_permission

```rust
pub async fn delete_permission(
    pool: &State<sqlx::Pool<MySql>>,
    id: i64,
) -> (rocket::http::Status, String) {
    // ... implementation
}
```

