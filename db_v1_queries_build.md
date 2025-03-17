# build (src/db/v1/queries)

Path: `src/db/v1/queries/build.rs`

## Public Items

* `pub async fn list_builds_paginated`
* `pub async fn list_builds_for_app_paginated`
* `pub async fn get_build_by_id`
* `pub async fn create_build`
* `pub async fn update_build`
* `pub async fn delete_build`
* `pub async fn delete_builds_for_app`

## Public API Reference

### pub async fn list_builds_paginated(

```rust
pub async fn list_builds_paginated(
```

### pub async fn list_builds_for_app_paginated(

```rust
pub async fn list_builds_for_app_paginated(
```

### async fn get_build_by_id(pool: &Pool<MySql>, id: i...

```rust
pub async fn get_build_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Build> {
    let build = sqlx::query_as::<_, Build>("SELECT * FROM builds WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch build")?;
```

### pub async fn create_build(

```rust
pub async fn create_build(
```

### pub async fn update_build(

```rust
pub async fn update_build(
```

### async fn delete_build(pool: &Pool<MySql>, id: i64)...

```rust
pub async fn delete_build(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    sqlx::query("DELETE FROM builds WHERE id = ?")
        .bind(id)
        .execute(pool)
        .await
        .context("Failed to delete build")?;
```

### async fn delete_builds_for_app(pool: &Pool<MySql>,...

```rust
pub async fn delete_builds_for_app(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<()> {
    sqlx::query("DELETE FROM builds WHERE app_id = ?")
        .bind(app_id)
        .execute(pool)
        .await
        .context("Failed to delete builds for app")?;
```

