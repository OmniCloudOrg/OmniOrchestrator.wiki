# metadata (src/db/v1/queries)

Path: `src/db/v1/queries/metadata.rs`

## Table of Contents

* [async fn create_meta_table](#create_meta_table)
* [async fn get_meta_value](#get_meta_value)
* [async fn set_meta_value](#set_meta_value)
* [async fn meta_table_exists](#meta_table_exists)
* [async fn cleanup_duplicate_keys](#cleanup_duplicate_keys)
* [async fn initialize_metadata_system](#initialize_metadata_system)
* [struct MetadataCache](#metadatacache)
* [fn new](#new)
* [async fn get](#get)
* [async fn set](#set)
* [async fn refresh_cache](#refresh_cache)

## Public Items

### async fn create_meta_table

Creates the metadata table in the database if it doesn't already exist.This function ensures that the system has a place to store key-value metadata.It uses a mutex to prevent multiple threads from attempting to create the tablesimultaneously, and includes schema optimizations like indices and uniqueness constraints.# Arguments* `pool` - Database connection pool for executing the query# Returns* `Ok(())` - Table was successfully created or already existed* `Err(anyhow::Error)` - Failed to create the table# ConcurrencyThis function acquires the global metadata mutex to ensure thread safety.If the table already exists, it returns immediately without performing any changes.# SchemaThe metadata table is created with the following schema:- `id`: Auto-incrementing primary key- `key`: Unique string identifier (indexed for fast lookups)- `value`: Text field storing the metadata value- `created_at`: Timestamp of when the record was created- `updated_at`: Timestamp of the last update to the record

```rust
pub async fn create_meta_table(pool: &Pool<MySql>) -> Result<()> {
    // Acquire a lock to ensure only one thread can modify the metadata table at a time
    let _lock = METADATA_MUTEX.lock().await;
```

### async fn get_meta_value

Retrieves a metadata value by its key.This function performs a simple lookup in the metadata table to retrievethe value associated with the provided key.# Arguments* `pool` - Database connection pool for executing the query* `key` - The unique key whose value to retrieve# Returns* `Ok(String)` - Successfully retrieved the value for the key* `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist# Error HandlingReturns an error if the key doesn't exist in the metadata table or if a databaseerror occurs during the query execution.# ConcurrencyThis function doesn't acquire the metadata mutex since it only performs a readoperation, which doesn't risk data corruption.

```rust
pub async fn get_meta_value(pool: &Pool<MySql>, key: &str) -> Result<String> {
    // No need for mutex here since we're only reading
    let value = sqlx::query_scalar::<_, String>("SELECT value FROM metadata WHERE `key` = ?")
        .bind(key)
        .fetch_one(pool)
        .await
```

### async fn set_meta_value

Sets a metadata value for a specific key.This function stores a key-value pair in the metadata table. If the key alreadyexists, its value is updated. The operation is performed atomically within atransaction and is protected by a mutex to prevent concurrent modifications.# Arguments* `pool` - Database connection pool for executing the query* `key` - The unique key to associate with the value* `value` - The value to store# Returns* `Ok(())` - Successfully stored the key-value pair* `Err(anyhow::Error)` - Failed to store the key-value pair# ConcurrencyThis function acquires the global metadata mutex to ensure thread safetywhen multiple threads attempt to modify the same key.# Transaction HandlingThis function uses a database transaction that:1. Deletes any existing entries with the same key2. Inserts the new key-value pairIf any part of this operation fails, the entire transaction is rolled back,preserving data consistency.

```rust
pub async fn set_meta_value(pool: &Pool<MySql>, key: &str, value: &str) -> Result<()> {
    // Acquire a lock to ensure only one thread can modify a key at a time
    let _lock = METADATA_MUTEX.lock().await;
```

### async fn meta_table_exists

Checks if the metadata table exists in the database.This function provides a thread-safe way to check if the metadata tablehas been created in the database.# Arguments* `pool` - Database connection pool for executing the query# Returns* `Ok(bool)` - True if the table exists, false otherwise* `Err(anyhow::Error)` - Failed to check if the table exists# ConcurrencyThis function doesn't acquire the metadata mutex since it only performs a readoperation, which doesn't risk data corruption.

```rust
pub async fn meta_table_exists(pool: &Pool<MySql>) -> Result<bool> {
    // No need for mutex here since we're only reading
    meta_table_exists_internal(pool).await
}

```

### async fn cleanup_duplicate_keys

Cleans up duplicate metadata keys in a thread-safe manner.This function provides a public, mutex-protected interface to clean upduplicate keys in the metadata table. It ensures that only one threadcan perform this operation at a time.# Arguments* `pool` - Database connection pool for executing the query# Returns* `Ok(usize)` - Number of duplicate entries that were removed* `Err(anyhow::Error)` - Failed to clean up duplicate keys# ConcurrencyThis function acquires the global metadata mutex to ensure thread safetywhen cleaning up duplicate keys.# Use CasesThis function is useful for:- Periodic maintenance of the metadata table- Resolving inconsistencies that might have been introduced by bugs- Cleaning up after schema migrations or application upgrades

```rust
pub async fn cleanup_duplicate_keys(pool: &Pool<MySql>) -> Result<usize> {
    let _lock = METADATA_MUTEX.lock().await;
```

### async fn initialize_metadata_system

Initializes the metadata system, ensuring the table exists and is clean.This function provides a safe way to initialize the metadata system by:1. Creating the metadata table if it doesn't exist2. Cleaning up any duplicate keys that might existIt's designed to be called during application startup to ensure the metadatasystem is in a consistent state before it's used.# Arguments* `pool` - Database connection pool for executing the query# Returns* `Ok(())` - Successfully initialized the metadata system* `Err(anyhow::Error)` - Failed to initialize the metadata system# ConcurrencyThis function acquires the global metadata mutex to ensure thread safetyduring initialization.# WarningIf duplicate keys are found and cleaned up during initialization, an erroris logged as this could indicate issues with the application's use of themetadata API.

```rust
pub async fn initialize_metadata_system(pool: &Pool<MySql>) -> Result<()> {
    let _lock = METADATA_MUTEX.lock().await;
```

### struct MetadataCache

Cache implementation for metadata to reduce database access.This cache maintains an in-memory copy of metadata values to minimizedatabase queries. It provides methods to get and set values, as well asto refresh the entire cache from the database.# Fields* `pool` - Database connection pool for executing queries* `cache` - In-memory hash map storing key-value pairs# Thread SafetyThis struct is not thread-safe on its own and should either be used from asingle thread or wrapped in a synchronization primitive like `Arc<Mutex<MetadataCache>>`.# Performance ConsiderationsThe cache can significantly reduce database load for frequently accessedmetadata values, but it can become stale if other processes modify themetadata table directly. Use `refresh_cache` periodically or after expectedexternal changes.

```rust
pub struct MetadataCache {
    pool: Pool<MySql>,
    cache: HashMap<String, String>,
}
```

### fn new

Creates a new metadata cache with an empty cache and the provided database pool.# Arguments* `pool` - Database connection pool for executing queries# ReturnsA new `MetadataCache` instance with an empty cache

```rust
    pub fn new(pool: Pool<MySql>) -> Self {
        Self {
    // ... implementation
}
```

### async fn get

Retrieves a metadata value by its key, using the cache when possible.This method first checks the in-memory cache for the requested key.If the key is not found in the cache, it queries the database andupdates the cache with the result.# Arguments* `key` - The unique key whose value to retrieve# Returns* `Ok(String)` - Successfully retrieved the value for the key* `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist# Cache BehaviorThis method:- Returns cached values without querying the database when possible- Automatically populates the cache with values fetched from the database- Does not refresh existing cache entries (use `refresh_cache` for that)

```rust
    pub async fn get(&mut self, key: &str) -> Result<String> {
        // Check cache first
        if let Some(value) = self.cache.get(key) {
    // ... implementation
}
```

### async fn set

Sets a metadata value for a specific key and updates the cache.This method updates both the database and the in-memory cache withthe new key-value pair. This ensures that subsequent `get` callswill return the updated value without requiring a database query.# Arguments* `key` - The unique key to associate with the value* `value` - The value to store# Returns* `Ok(())` - Successfully stored the key-value pair* `Err(anyhow::Error)` - Failed to store the key-value pair# Error HandlingIf the database update fails, the cache is not updated, ensuringconsistency between the cache and the database.

```rust
    pub async fn set(&mut self, key: &str, value: &str) -> Result<()> {
        // Update database
        set_meta_value(&self.pool, key, value).await?;
```

### async fn refresh_cache

Refreshes the entire cache from the database.This method clears the in-memory cache and reloads all metadata entriesfrom the database. It's useful when the cache might be stale due toexternal changes to the metadata table.# Returns* `Ok(())` - Successfully refreshed the cache* `Err(anyhow::Error)` - Failed to refresh the cache# Use CasesThis method is particularly useful in scenarios such as:- After application startup to prime the cache- After scheduled maintenance that might have modified metadata- When cache staleness is detected or suspected- Periodically in long-running applications to ensure cache freshness

```rust
    pub async fn refresh_cache(&mut self) -> Result<()> {
        // Clear cache
        self.cache.clear();
```

## All Public Items

### async fn create_meta_table

```rust
pub async fn create_meta_table(pool: &Pool<MySql>) -> Result<()> {
    // Acquire a lock to ensure only one thread can modify the metadata table at a time
    let _lock = METADATA_MUTEX.lock().await;
```

### async fn get_meta_value

```rust
pub async fn get_meta_value(pool: &Pool<MySql>, key: &str) -> Result<String> {
    // No need for mutex here since we're only reading
    let value = sqlx::query_scalar::<_, String>("SELECT value FROM metadata WHERE `key` = ?")
        .bind(key)
        .fetch_one(pool)
        .await
```

### async fn set_meta_value

```rust
pub async fn set_meta_value(pool: &Pool<MySql>, key: &str, value: &str) -> Result<()> {
    // Acquire a lock to ensure only one thread can modify a key at a time
    let _lock = METADATA_MUTEX.lock().await;
```

### async fn meta_table_exists

```rust
pub async fn meta_table_exists(pool: &Pool<MySql>) -> Result<bool> {
    // No need for mutex here since we're only reading
    meta_table_exists_internal(pool).await
}

```

### async fn cleanup_duplicate_keys

```rust
pub async fn cleanup_duplicate_keys(pool: &Pool<MySql>) -> Result<usize> {
    let _lock = METADATA_MUTEX.lock().await;
```

### async fn initialize_metadata_system

```rust
pub async fn initialize_metadata_system(pool: &Pool<MySql>) -> Result<()> {
    let _lock = METADATA_MUTEX.lock().await;
```

### struct MetadataCache

```rust
pub struct MetadataCache {
    pool: Pool<MySql>,
    cache: HashMap<String, String>,
}
```

### fn new

```rust
    pub fn new(pool: Pool<MySql>) -> Self {
        Self {
    // ... implementation
}
```

### async fn get

```rust
    pub async fn get(&mut self, key: &str) -> Result<String> {
        // Check cache first
        if let Some(value) = self.cache.get(key) {
    // ... implementation
}
```

### async fn set

```rust
    pub async fn set(&mut self, key: &str, value: &str) -> Result<()> {
        // Update database
        set_meta_value(&self.pool, key, value).await?;
```

### async fn refresh_cache

```rust
    pub async fn refresh_cache(&mut self) -> Result<()> {
        // Clear cache
        self.cache.clear();
```

