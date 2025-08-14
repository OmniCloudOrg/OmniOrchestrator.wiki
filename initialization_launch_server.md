# launch_server (src/initialization)

Path: `src/initialization/launch_server.rs`

## Table of Contents

* [async fn launch_server](#async-fn-launch_server)

## Public Items

### async fn launch_server

#### Definition

```rust
pub async fn launch_server(
    port: u16,
    db_manager: Arc<DatabaseManager>,
    pool: sqlx::MySqlPool,
    cluster_manager: Arc<RwLock<crate::cluster::ClusterManager>>,
    clickhouse_client: clickhouse::Client,
    shared_state_for_server: Arc<RwLock<SharedState>>,
) -> Result<(), Box<dyn std::error::Error>> {
    // ... function body
}
```

#### Documentation

Builds and launches the Rocket server with the provided configuration and dependencies. 

##### Arguments

* `port` - The port to bind the server to.
* `db_manager` - Shared database manager instance.
* `pool` - Main database pool.
* `cluster_manager` - Shared cluster manager instance.
* `clickhouse_client` - ClickHouse client instance.
* `shared_state_for_server` - Shared state for the server.
##### Errors

Returns an error if the Rocket server fails to launch.

