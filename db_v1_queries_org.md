# org (src/db/v1/queries)

Path: `src/db/v1/queries/org.rs`

## Public Items

* `pub async fn list_orgs`
* `pub async fn get_org_by_id`
* `pub async fn create_org`
* `pub async fn update_org`
* `pub async fn delete_org`
* `pub async fn add_org_member`
* `pub async fn remove_org_member`
* `pub async fn update_org_member_role`

## Public API Reference

### async fn list_orgs(pool: &Pool<MySql>) -> anyhow::...

```rust
pub async fn list_orgs(pool: &Pool<MySql>) -> anyhow::Result<Vec<Org>> {
    let orgs = sqlx::query_as::<_, Org>("SELECT * FROM orgs ORDER BY created_at DESC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch organizations")?;
```

### async fn get_org_by_id(pool: &Pool<MySql>, id: i64...

```rust
pub async fn get_org_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Org> {
    let org = sqlx::query_as::<_, Org>("SELECT * FROM orgs WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch organization")?;
```

### async fn create_org(pool: &Pool<MySql>, name: &str...

```rust
pub async fn create_org(pool: &Pool<MySql>, name: &str) -> anyhow::Result<Org> {
    let mut tx = pool.begin().await?;
```

### async fn update_org(pool: &Pool<MySql>, id: i64, n...

```rust
pub async fn update_org(pool: &Pool<MySql>, id: i64, name: &str) -> anyhow::Result<Org> {
    let mut tx = pool.begin().await?;
```

### async fn delete_org(pool: &Pool<MySql>, id: i64) -...

```rust
pub async fn delete_org(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### pub async fn add_org_member(

```rust
pub async fn add_org_member(
```

### pub async fn remove_org_member(

```rust
pub async fn remove_org_member(
```

### pub async fn update_org_member_role(

```rust
pub async fn update_org_member_role(
```

