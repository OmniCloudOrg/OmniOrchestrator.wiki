# permissions (src/api/v1)

Path: `src/api/v1/permissions.rs`

## Public Items

* `pub async fn get_permission_by_id`
* `pub async fn list_permission`
* `pub async fn create_permission`
* `pub async fn delete_permission`

## Public API Reference

### pub async fn get_permission_by_id(

```rust
pub async fn get_permission_by_id(
```

### async fn list_permission(pool: &State<sqlx::Pool<M...

```rust
pub async fn list_permission(pool: &State<sqlx::Pool<MySql>>) -> Json<Vec<tables::Permission>> {
    let permissions = db::permission::list_permissions(pool).await.unwrap();
```

### pub async fn create_permission(

```rust
pub async fn create_permission(
```

### pub async fn delete_permission(

```rust
pub async fn delete_permission(
```

