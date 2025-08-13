# endpoints (src)

Path: `src/endpoints.rs`

## Module Documentation

Core API endpoints for the OmniOrchestrator server.

This module provides essential HTTP endpoints for monitoring and managing
the OmniOrchestrator cluster. These endpoints serve as the primary interface
for external systems to query the health and status of the cluster.

## Table of Contents

* [async fn health_check](#async-fn-health_check)
* [async fn cluster_status](#async-fn-cluster_status)

## Public Items

### async fn health_check

#### Definition

```rust
pub async fn health_check() -> rocket::serde::json::Json<ApiResponse> {
    log::debug!("Health check endpoint called");
```

#### Documentation

Health check endpoint that provides basic service availability status.  This endpoint is used by load balancers, monitoring systems, and other external services to determine if the OmniOrchestrator service is running and responding to requests. It returns a simple JSON response indicating service availability. 

##### Returns

 A JSON response with status "ok" and basic cluster information.

### async fn cluster_status

#### Definition

```rust
pub async fn cluster_status(
    state: &rocket::State<Arc<RwLock<SharedState>>>,
    cluster: &rocket::State<Arc<RwLock<ClusterManager>>>,
) -> rocket::serde::json::Json<ApiResponse> {
    // ... function body
}
```

#### Documentation

Provides detailed cluster status information including node roles and membership.  This endpoint returns comprehensive information about the current state of the OmniOrchestrator cluster, including which node is the leader, cluster membership, and the role of the current node. This information is crucial for cluster monitoring and debugging distributed system issues. 

##### Arguments

* `state` - Shared state containing node role and cluster information
* `cluster` - Cluster manager with information about all known nodes
 

##### Returns

 A JSON response containing: - Overall cluster status - Current node's role (leader/follower) - List of all known cluster nodes

