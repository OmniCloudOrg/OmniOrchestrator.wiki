# initialization (src)

Path: `src/initialization.rs`

## Module Documentation

Initialization utilities for OmniOrchestrator

This module provides setup routines for logging, database connections, ClickHouse integration,
schema initialization, and authentication configuration. Each function is designed to be called
during application startup to ensure all subsystems are properly initialized and ready for use.

# Functions
- `setup_logging`: Initializes the logger with colored output and info-level filtering.
- `setup_database`: Connects to the deployment database, registers platforms, and pre-initializes pools.
- `setup_clickhouse`: Establishes a connection to ClickHouse and validates connectivity.
- `setup_schema`: Loads and initializes the ClickHouse schema from SQL files.
- `create_auth_config`: Constructs the authentication config from environment variables.

## Table of Contents

* [async fn setup_logging](#async-fn-setup_logging)
* [async fn setup_database](#async-fn-setup_database)
* [async fn setup_clickhouse](#async-fn-setup_clickhouse)
* [async fn setup_schema](#async-fn-setup_schema)
* [fn create_auth_config](#fn-create_auth_config)
* [fn start_peer_discovery](#fn-start_peer_discovery)
* [fn setup_cluster_management](#fn-setup_cluster_management)
* [fn start_leader_election](#fn-start_leader_election)

## Public Items

### async fn setup_logging

#### Definition

```rust
pub async fn setup_logging() {
    Builder::new()
        .filter_level(log::LevelFilter::Info)
        .format(|buf, record| {
    // ... function body
}
```

#### Documentation

Initializes the global logger for the application.  Sets up colored output, info-level filtering, and a custom format for log messages. This should be called once at startup before any logging occurs. 

##### Example

```rust setup_logging().await; ```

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

### async fn setup_clickhouse

#### Definition

```rust
pub async fn setup_clickhouse() -> Result<clickhouse::Client> {
    // Load ClickHouse URL from environment or .env file
    let clickhouse_url = env::var("CLICKHOUSE_URL").unwrap_or_else(|_| {
    // ... function body
}
```

#### Documentation

Initializes and tests the connection to the ClickHouse database.  - Loads the ClickHouse URL from environment variables or defaults. - Creates a ClickHouse client and attempts a test query to verify connectivity. - Panics if the connection test fails. 

##### Returns

Returns a configured `clickhouse::Client` ready for use.

### async fn setup_schema

#### Definition

```rust
pub async fn setup_schema(
    clickhouse_client: &clickhouse::Client,
    pool: &sqlx::Pool<sqlx::MySql>
) -> Result<()> {
    // ... function body
}
```

#### Documentation

Loads and initializes the ClickHouse schema from SQL files.  - Retrieves the current schema version from the MySQL metadata table. - Constructs the path to the schema file based on the version. - Initializes the ClickHouse schema by executing the SQL file. - Panics if schema initialization fails. 

##### Arguments

* `clickhouse_client` - Reference to the ClickHouse client.
* `pool` - Reference to the MySQL connection pool.
##### Errors

Returns an error if schema loading or initialization fails.

### fn create_auth_config

#### Definition

```rust
pub fn create_auth_config() -> AuthConfig {
    AuthConfig {
    // ... function body
}
```

#### Documentation

Constructs the authentication configuration from environment variables.  - Loads the JWT secret and token expiry hours from environment variables. - Panics if `JWT_SECRET` is not set or if `TOKEN_EXPIRY_HOURS` is invalid. 

##### Returns

Returns an `AuthConfig` struct with the loaded values.

### fn start_peer_discovery

#### Definition

```rust
pub fn start_peer_discovery(port: u16) {
    log::info!("{}", "Starting peer discovery background task".magenta());
```

### fn setup_cluster_management

#### Definition

```rust
pub fn setup_cluster_management() -> (Arc<RwLock<SharedState>>, Arc<str>) {
    // Initialize node state and cluster management
    let node_id: Arc<str> =
        format!("{}:{}", SERVER_CONFIG.address.clone(), SERVER_CONFIG.port).into();
```

### fn start_leader_election

#### Definition

```rust
pub fn start_leader_election(shared_state: Arc<RwLock<SharedState>>, node_id: Arc<str>) {
    // Initialize and start leader election
    log::info!("{}", "Initializing leader election process".green());
```

