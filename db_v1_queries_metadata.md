# metadata (src/db/v1/queries)

Path: `src/db/v1/queries/metadata.rs`

## Public Items

* `pub async fn create_meta_table`
* `pub async fn get_meta_value`
* `pub async fn set_meta_value`
* `pub async fn meta_table_exists`
* `pub async fn cleanup_duplicate_keys`
* `pub async fn initialize_metadata_system`
* `pub struct MetadataCache `

## Public API Reference

### async fn create_meta_table(pool: &Pool<MySql>) -> ...

```rust
pub async fn create_meta_table(pool: &Pool<MySql>) -> Result<()> {
    // Acquire a lock to ensure only one thread can modify the metadata table at a time
    let _lock = METADATA_MUTEX.lock().await;
```

### async fn get_meta_value(pool: &Pool<MySql>, key: &...

```rust
pub async fn get_meta_value(pool: &Pool<MySql>, key: &str) -> Result<String> {
    // No need for mutex here since we're only reading
    let value = sqlx::query_scalar::<_, String>("SELECT value FROM metadata WHERE `key` = ?")
        .bind(key)
        .fetch_one(pool)
        .await
        .context(format!("Failed to fetch metadata value for key '{}'", key))?;
```

### async fn set_meta_value(pool: &Pool<MySql>, key: &...

```rust
pub async fn set_meta_value(pool: &Pool<MySql>, key: &str, value: &str) -> Result<()> {
    // Acquire a lock to ensure only one thread can modify a key at a time
    let _lock = METADATA_MUTEX.lock().await;
```

### async fn meta_table_exists(pool: &Pool<MySql>) -> ...

```rust
pub async fn meta_table_exists(pool: &Pool<MySql>) -> Result<bool> {
    // No need for mutex here since we're only reading
    meta_table_exists_internal(pool).await
}
```

### async fn cleanup_duplicate_keys(pool: &Pool<MySql>...

```rust
pub async fn cleanup_duplicate_keys(pool: &Pool<MySql>) -> Result<usize> {
    let _lock = METADATA_MUTEX.lock().await;
```

### async fn initialize_metadata_system(pool: &Pool<My...

```rust
pub async fn initialize_metadata_system(pool: &Pool<MySql>) -> Result<()> {
    let _lock = METADATA_MUTEX.lock().await;
```

### struct MetadataCache {
    /// Database connection...

```rust
pub struct MetadataCache { ... }
```

