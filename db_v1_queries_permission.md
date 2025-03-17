# permission (src/db/v1/queries)

Path: `src/db/v1/queries/permission.rs`

## Public Items

* `pub async fn list_roles`
* `pub async fn get_role_by_id`
* `pub async fn create_role`
* `pub async fn update_role`
* `pub async fn delete_role`
* `pub async fn list_permissions`
* `pub async fn get_permission_by_id`
* `pub async fn create_permission`
* `pub async fn update_permission`
* `pub async fn delete_permission`
* `pub async fn assign_permission_to_role`
* `pub async fn remove_permission_from_role`
* `pub async fn get_role_permissions`
* `pub async fn assign_role_to_user`
* `pub async fn remove_role_from_user`
* `pub async fn get_user_roles`
* `pub async fn get_user_permissions`

## Public API Reference

### async fn list_roles(pool: &Pool<MySql>) -> anyhow:...

```rust
pub async fn list_roles(pool: &Pool<MySql>) -> anyhow::Result<Vec<Role>> {
    let roles = sqlx::query_as::<_, Role>("SELECT * FROM roles ORDER BY created_at DESC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch roles")?;
```

### async fn get_role_by_id(pool: &Pool<MySql>, id: i6...

```rust
pub async fn get_role_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Role> {
    let role = sqlx::query_as::<_, Role>("SELECT * FROM roles WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch role")?;
```

### pub async fn create_role(

```rust
pub async fn create_role(
```

### pub async fn update_role(

```rust
pub async fn update_role(
```

### async fn delete_role(pool: &Pool<MySql>, id: i64) ...

```rust
pub async fn delete_role(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### async fn list_permissions(pool: &Pool<MySql>) -> a...

```rust
pub async fn list_permissions(pool: &Pool<MySql>) -> anyhow::Result<Vec<Permission>> {
    let permissions = sqlx::query_as::<_, Permission>("SELECT * FROM permissions ORDER BY id ASC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch permissions")?;
```

### async fn get_permission_by_id(pool: &Pool<MySql>, ...

```rust
pub async fn get_permission_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Permission> {
    let permission = sqlx::query_as::<_, Permission>("SELECT * FROM permissions WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch permission")?;
```

### pub async fn create_permission(

```rust
pub async fn create_permission(
```

### pub async fn update_permission(

```rust
pub async fn update_permission(
```

### async fn delete_permission(pool: &Pool<MySql>, id:...

```rust
pub async fn delete_permission(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### pub async fn assign_permission_to_role(

```rust
pub async fn assign_permission_to_role(
```

### pub async fn remove_permission_from_role(

```rust
pub async fn remove_permission_from_role(
```

### pub async fn get_role_permissions(

```rust
pub async fn get_role_permissions(
```

### pub async fn assign_role_to_user(

```rust
pub async fn assign_role_to_user(
```

### pub async fn remove_role_from_user(

```rust
pub async fn remove_role_from_user(
```

### async fn get_user_roles(pool: &Pool<MySql>, user_i...

```rust
pub async fn get_user_roles(pool: &Pool<MySql>, user_id: i64) -> anyhow::Result<Vec<Role>> {
    let roles = sqlx::query_as::<_, Role>(
        r#"SELECT r.* FROM roles r
        JOIN role_user ru ON r.id = ru.role_id
        WHERE ru.user_id = ?
        ORDER BY r.created_at DESC"#,
    )
    .bind(user_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch user roles")?;
```

### pub async fn get_user_permissions(

```rust
pub async fn get_user_permissions(
```

