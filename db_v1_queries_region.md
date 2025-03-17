# region (src/db/v1/queries)

Path: `src/db/v1/queries/region.rs`

## Public Items

* `pub async fn list_regions`
* `pub async fn get_region_by_id`
* `pub async fn create_region`
* `pub async fn update_region_status`
* `pub async fn delete_region`
* `pub async fn get_active_regions`

## Public API Reference

### pub async fn list_regions(

```rust
pub async fn list_regions(
```

### async fn get_region_by_id(pool: &Pool<MySql>, id: ...

```rust
pub async fn get_region_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Region> {
    let region = sqlx::query_as::<_, Region>("SELECT * FROM regions WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch region")?;
```

### pub async fn create_region(

```rust
pub async fn create_region(
```

### pub async fn update_region_status(

```rust
pub async fn update_region_status(
```

### async fn delete_region(pool: &Pool<MySql>, id: i64...

```rust
pub async fn delete_region(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### async fn get_active_regions(pool: &Pool<MySql>) ->...

```rust
pub async fn get_active_regions(pool: &Pool<MySql>) -> anyhow::Result<Vec<Region>> {
    let regions = sqlx::query_as::<_, Region>(
        "SELECT * FROM regions WHERE status = 'active' ORDER BY created_at DESC",
    )
    .fetch_all(pool)
    .await
    .context("Failed to fetch active regions")?;
```

