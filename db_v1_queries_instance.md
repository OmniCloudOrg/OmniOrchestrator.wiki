# instance (src/db/v1/queries)

Path: `src/db/v1/queries/instance.rs`

## Public Items

* `pub async fn list_instances`
* `pub async fn get_instance_by_id`
* `pub async fn create_instance`
* `pub async fn update_instance_status`
* `pub async fn delete_instance`
* `pub async fn get_running_instances`
* `pub async fn count_running_instances`
* `pub async fn terminate_all_instances`

## Public API Reference

### async fn list_instances(pool: &Pool<MySql>, app_id...

```rust
pub async fn list_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Instance>> {
    let instances = sqlx::query_as::<_, Instance>(
        "SELECT * FROM instances WHERE app_id = ? ORDER BY created_at DESC",
    )
    .bind(app_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch instances")?;
```

### async fn get_instance_by_id(pool: &Pool<MySql>, id...

```rust
pub async fn get_instance_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Instance> {
    let instance = sqlx::query_as::<_, Instance>("SELECT * FROM instances WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch instance")?;
```

### pub async fn create_instance(

```rust
pub async fn create_instance(
```

### pub async fn update_instance_status(

```rust
pub async fn update_instance_status(
```

### async fn delete_instance(pool: &Pool<MySql>, id: i...

```rust
pub async fn delete_instance(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### pub async fn get_running_instances(

```rust
pub async fn get_running_instances(
```

### async fn count_running_instances(pool: &Pool<MySql...

```rust
pub async fn count_running_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<i64> {
    let count = sqlx::query_scalar::<_, i64>(
        r#"SELECT COUNT(*) FROM instances 
        WHERE app_id = ? AND instance_status = 'running'"#,
    )
    .bind(app_id)
    .fetch_one(pool)
    .await
    .context("Failed to count running instances")?;
```

### async fn terminate_all_instances(pool: &Pool<MySql...

```rust
pub async fn terminate_all_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

