# api_models (src)

Path: `src/api_models.rs`

## Module Documentation

API models for the OmniOrchestrator

These are the general API models used by the OmniOrchestrator
service outside the primary platform routes located in
/scr/schema/VERSION/api

## Table of Contents

* [struct ClusterStatusMessage](#struct-ClusterStatusMessage)
* [struct ApiResponse](#struct-ApiResponse)

## Public Items

### struct ClusterStatusMessage

#### Definition

```rust
pub struct ClusterStatusMessage {
    pub node_roles: String,
    pub cluster_nodes: Vec<NodeInfo>,
}
```

### struct ApiResponse

#### Definition

```rust
pub struct ApiResponse {
    pub status: String,
    pub message: ClusterStatusMessage,
```

