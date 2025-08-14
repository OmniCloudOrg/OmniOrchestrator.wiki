# setup_cluster_management (src/initialization)

Path: `src/initialization/setup_cluster_management.rs`

## Table of Contents

* [fn setup_cluster_management](#fn-setup_cluster_management)

## Public Items

### fn setup_cluster_management

#### Definition

```rust
pub fn setup_cluster_management() -> (Arc<RwLock<SharedState>>, Arc<str>) {
    // Initialize node state and cluster management
    let node_id: Arc<str> =
        format!("{}:{}", SERVER_CONFIG.address.clone(), SERVER_CONFIG.port).into();
```

