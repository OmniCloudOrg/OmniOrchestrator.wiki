# server (src)

Path: `src/server.rs`

## Table of Contents

* [trait RocketExt](#trait-RocketExt)
* [fn build_rocket](#fn-build_rocket)

## Public Items

### trait RocketExt

#### Definition

```rust
pub trait RocketExt {
    fn mount_routes(self, routes: Vec<(&'static str, Vec<rocket::Route>)>) -> Self;
}
```

### fn build_rocket

#### Definition

```rust
pub fn build_rocket(
    port: u16,
    db_manager: Arc<DatabaseManager>,
    pool: sqlx::Pool<sqlx::MySql>,
    cluster_manager: Arc<RwLock<ClusterManager>>,
    clickhouse_client: clickhouse::Client,
    shared_state: Arc<RwLock<SharedState>>,
    auth_config: AuthConfig,
) -> Rocket<Build> {
    // ... function body
}
```

