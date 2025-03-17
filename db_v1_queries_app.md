# app (src/db/v1/queries)

Path: `src/db/v1/queries/app.rs`

## Public Items

* `pub async fn list_apps`
* `pub async fn get_app_by_id`
* `pub async fn get_apps_by_org`
* `pub async fn create_app`
* `pub async fn update_app`
* `pub async fn delete_app`
* `pub async fn set_maintenance_mode`

## Public API Reference

### async fn list_apps(pool: &Pool<MySql>, page: i64, ...

```rust
pub async fn list_apps(pool: &Pool<MySql>, page: i64, per_page: i64) -> anyhow::Result<Vec<App>> {
    println!("Attempting to fetch apps from database...");
```

### async fn get_app_by_id(pool: &Pool<MySql>, id: i64...

```rust
pub async fn get_app_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<App> {
    let app = sqlx::query_as::<_, App>("SELECT * FROM apps WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch app")?;
```

### async fn get_apps_by_org(pool: &Pool<MySql>, org_i...

```rust
pub async fn get_apps_by_org(pool: &Pool<MySql>, org_id: i64) -> anyhow::Result<Vec<App>> {
    let apps =
        sqlx::query_as::<_, App>("SELECT * FROM apps WHERE org_id = ? ORDER BY created_at DESC")
            .bind(org_id)
            .fetch_all(pool)
            .await
            .context("Failed to fetch org apps")?;
```

### pub async fn create_app(

```rust
pub async fn create_app(
```

### pub async fn update_app(

```rust
pub async fn update_app(
```

### async fn delete_app(pool: &Pool<MySql>, id: i64) -...

```rust
pub async fn delete_app(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### pub async fn set_maintenance_mode(

```rust
pub async fn set_maintenance_mode(
```

