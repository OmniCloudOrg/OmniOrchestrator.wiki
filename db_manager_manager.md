# manager (src/db_manager)

Path: `src/db_manager/manager.rs`

## Table of Contents

* [struct DatabaseManager](#struct-DatabaseManager)
* [async fn new](#async-fn-new)
* [async fn initialize_main_schema](#async-fn-initialize_main_schema)
* [fn get_main_pool](#fn-get_main_pool)
* [async fn get_platform_pool](#async-fn-get_platform_pool)
* [async fn get_all_platforms](#async-fn-get_all_platforms)
* [async fn create_platform](#async-fn-create_platform)
* [async fn delete_platform](#async-fn-delete_platform)

## Public Items

### struct DatabaseManager

#### Definition

```rust
pub struct DatabaseManager {
    /// Connection manager for database pools
    connection_manager: ConnectionManager,
}
```

#### Documentation

Central manager for all database operations

### async fn new

#### Definition

```rust
    pub async fn new(connection_url: &str) -> Result<Self, DatabaseError> {
        // Create connection manager
        let connection_manager = ConnectionManager::new(connection_url).await?;
```

#### Documentation

Creates a new database manager

### async fn initialize_main_schema

#### Definition

```rust
    pub async fn initialize_main_schema(&self) -> Result<(), DatabaseError> {
        MigrationManager::initialize_main_schema(self).await
    }

    /// Gets the main database pool
    pub fn get_main_pool(&self) -> &Pool<MySql> {
    // ... function body
}
```

#### Documentation

Initializes the main database schema

### fn get_main_pool

#### Definition

```rust
    pub fn get_main_pool(&self) -> &Pool<MySql> {
        self.connection_manager.main_pool()
    }

    /// Gets or initializes a platform database
    pub async fn get_platform_pool(
        &self,
        platform_name: &String,
        platform_id: i64,
    ) -> Result<Pool<MySql>, DatabaseError> {
    // ... function body
}
```

#### Documentation

Gets the main database pool

### async fn get_platform_pool

#### Definition

```rust
    pub async fn get_platform_pool(
        &self,
        platform_name: &String,
        platform_id: i64,
    ) -> Result<Pool<MySql>, DatabaseError> {
    // ... function body
}
```

#### Documentation

Gets or initializes a platform database

### async fn get_all_platforms

#### Definition

```rust
    pub async fn get_all_platforms(&self) -> Result<Vec<Platform>, DatabaseError> {
        let pool = self.connection_manager.main_pool();
```

#### Documentation

Gets all available platforms

### async fn create_platform

#### Definition

```rust
    pub async fn create_platform(
        &self,
        db_manager: &db_manager::DatabaseManager,
        platform: Platform
    ) -> Result<i64, DatabaseError> {
    // ... function body
}
```

#### Documentation

Creates a new platform in the main database and initializes its schema

### async fn delete_platform

#### Definition

```rust
    pub async fn delete_platform(&self, platform_id: i64) -> Result<(), DatabaseError> {
        // Get platform details before deletion for logging
        let platform = self.get_platform_by_id(platform_id).await?;
```

#### Documentation

Deletes a platform and its associated database

