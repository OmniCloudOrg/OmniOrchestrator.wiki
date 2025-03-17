# user (src/db/v1/queries)

Path: `src/db/v1/queries/user.rs`

## Public Items

* `pub async fn list_users`
* `pub async fn get_user_by_id`
* `pub async fn get_user_by_email`
* `pub async fn create_user`
* `pub async fn update_user`
* `pub async fn delete_user`
* `pub async fn login_user`

## Public API Reference

### async fn list_users(pool: &Pool<MySql>) -> anyhow:...

```rust
pub async fn list_users(pool: &Pool<MySql>) -> anyhow::Result<Vec<User>> {
    let users = sqlx::query_as::<_, User>("SELECT * FROM users ORDER BY created_at DESC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch users")?;
```

### async fn get_user_by_id(pool: &Pool<MySql>, id: i6...

```rust
pub async fn get_user_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<User> {
    let user = sqlx::query_as::<_, User>("SELECT * FROM users WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch user")?;
```

### async fn get_user_by_email(pool: &Pool<MySql>, ema...

```rust
pub async fn get_user_by_email(pool: &Pool<MySql>, email: &str) -> anyhow::Result<User> {
    let user = sqlx::query_as::<_, User>("SELECT * FROM users WHERE email = ?")
        .bind(email)
        .fetch_one(pool)
        .await
        .context("Failed to fetch user by email")?;
```

### pub async fn create_user(

```rust
pub async fn create_user(
```

### pub async fn update_user(

```rust
pub async fn update_user(
```

### async fn delete_user(pool: &Pool<MySql>, id: i64) ...

```rust
pub async fn delete_user(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### pub async fn login_user(

```rust
pub async fn login_user(
```

