# setup_database (src/initialization)

Path: `src/initialization/setup_database.rs`

## Table of Contents

* [async fn setup_database](#async-fn-setup_database)

## Public Items

### async fn setup_database

#### Definition

```rust
pub async fn setup_database() -> Result<Arc<DatabaseManager>> {
    // Load database URL from environment or .env file
    let database_url = env::var("DATABASE_URL").unwrap_or_else(|_| {
    // ... function body
}
```

#### Documentation

Initializes the deployment database and registers all platforms.  - Loads the database URL from environment variables or falls back to defaults. - Connects to the database and wraps the manager in an `Arc` for shared access. - Discovers all platforms and pre-initializes their connection pools for fast access. 

##### Errors

Returns an error if the database connection or platform pool initialization fails.

