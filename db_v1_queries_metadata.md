# metadata (src/db/v1/queries)

Path: `src/db/v1/queries/metadata.rs`

## Table of Contents

* [async fn create_meta_table](#async-fn-create_meta_table)
* [async fn get_meta_value](#async-fn-get_meta_value)
* [async fn set_meta_value](#async-fn-set_meta_value)
* [async fn meta_table_exists](#async-fn-meta_table_exists)
* [async fn cleanup_duplicate_keys](#async-fn-cleanup_duplicate_keys)
* [async fn initialize_metadata_system](#async-fn-initialize_metadata_system)
* [struct MetadataCache ](#struct-MetadataCache-)

# Public Items

## async fn create_meta_table

```rust
pub async fn create_meta_table(pool: &Pool<MySql>) -> Result<()> {
```

The metadata table is created with the following schema:
- `id`: Auto-incrementing primary key
- `key`: Unique string identifier (indexed for fast lookups)
- `value`: Text field storing the metadata value
- `created_at`: Timestamp of when the record was created
- `updated_at`: Timestamp of the last update to the record

## async fn get_meta_value

```rust
pub async fn get_meta_value(pool: &Pool<MySql>, key: &str) -> Result<String> {
```

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.

## async fn set_meta_value

```rust
pub async fn set_meta_value(pool: &Pool<MySql>, key: &str, value: &str) -> Result<()> {
```

If any part of this operation fails, the entire transaction is rolled back,
preserving data consistency.

## async fn meta_table_exists

```rust
pub async fn meta_table_exists(pool: &Pool<MySql>) -> Result<bool> {
```

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.

## async fn cleanup_duplicate_keys

```rust
pub async fn cleanup_duplicate_keys(pool: &Pool<MySql>) -> Result<usize> {
```

This function is useful for:
- Periodic maintenance of the metadata table
- Resolving inconsistencies that might have been introduced by bugs
- Cleaning up after schema migrations or application upgrades

## async fn initialize_metadata_system

```rust
pub async fn initialize_metadata_system(pool: &Pool<MySql>) -> Result<()> {
```

If duplicate keys are found and cleaned up during initialization, an error
is logged as this could indicate issues with the application's use of the
metadata API.

## struct MetadataCache 

```rust
pub struct MetadataCache {
```

The cache can significantly reduce database load for frequently accessed
metadata values, but it can become stale if other processes modify the
metadata table directly. Use `refresh_cache` periodically or after expected
external changes.

