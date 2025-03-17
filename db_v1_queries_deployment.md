# deployment (src/db/v1/queries)

Path: `src/db/v1/queries/deployment.rs`

## Public Items

* `pub async fn list_builds`
* `pub async fn get_build_by_id`
* `pub async fn create_build`
* `pub async fn update_build_status`
* `pub async fn get_latest_successful_build`
* `pub async fn delete_build`
* `pub async fn get_app_builds`
* `pub async fn list_deployments`
* `pub async fn get_deployment_by_id`
* `pub async fn create_deployment`
* `pub async fn update_deployment_status`
* `pub async fn get_latest_deployment`
* `pub async fn get_successful_deployments`
* `pub async fn delete_deployment`
* `pub async fn get_app_deployments`
* `pub async fn get_deployment_with_build`

## Public API Reference

### async fn list_builds(pool: &Pool<MySql>, app_id: i...

```rust
pub async fn list_builds(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Build>> {
    let builds = sqlx::query_as::<_, Build>(
        "SELECT * FROM builds WHERE app_id = ? ORDER BY created_at DESC",
    )
    .bind(app_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch builds")?;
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

### pub async fn update_build_status(

```rust
pub async fn update_build_status(
```

### async fn get_latest_successful_build(pool: &Pool<M...

```rust
pub async fn get_latest_successful_build(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Build> {
    let build = sqlx::query_as::<_, Build>(
        r#"SELECT * FROM builds 
        WHERE app_id = ? AND status = 'succeeded'
        ORDER BY created_at DESC LIMIT 1"#,
    )
    .bind(app_id)
    .fetch_one(pool)
    .await
    .context("Failed to fetch latest successful build")?;
```

### async fn delete_build(pool: &Pool<MySql>, id: i64)...

```rust
pub async fn delete_build(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### pub async fn get_app_builds(

```rust
pub async fn get_app_builds(
```

### async fn list_deployments(pool: &Pool<MySql>, app_...

```rust
pub async fn list_deployments(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Deployment>> {
    let deployments = sqlx::query_as::<_, Deployment>(
        "SELECT * FROM deployments WHERE app_id = ? ORDER BY created_at DESC",
    )
    .bind(app_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch deployments")?;
```

### async fn get_deployment_by_id(pool: &Pool<MySql>, ...

```rust
pub async fn get_deployment_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Deployment> {
    let deployment = sqlx::query_as::<_, Deployment>("SELECT * FROM deployments WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch deployment")?;
```

### pub async fn create_deployment(

```rust
pub async fn create_deployment(
```

### pub async fn update_deployment_status(

```rust
pub async fn update_deployment_status(
```

### async fn get_latest_deployment(pool: &Pool<MySql>,...

```rust
pub async fn get_latest_deployment(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Deployment> {
    let deployment = sqlx::query_as::<_, Deployment>(
        r#"SELECT * FROM deployments 
        WHERE app_id = ? 
        ORDER BY created_at DESC 
        LIMIT 1"#,
    )
    .bind(app_id)
    .fetch_one(pool)
    .await
    .context("Failed to fetch latest deployment")?;
```

### pub async fn get_successful_deployments(

```rust
pub async fn get_successful_deployments(
```

### async fn delete_deployment(pool: &Pool<MySql>, id:...

```rust
pub async fn delete_deployment(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### pub async fn get_app_deployments(

```rust
pub async fn get_app_deployments(
```

### pub async fn get_deployment_with_build(

```rust
pub async fn get_deployment_with_build(
```

