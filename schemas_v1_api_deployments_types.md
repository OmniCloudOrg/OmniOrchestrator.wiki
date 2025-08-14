# types (src/schemas/v1/api/deployments)

Path: `src/schemas/v1/api/deployments/types.rs`

## Table of Contents

* [struct CreateDeploymentRequest](#struct-CreateDeploymentRequest)
* [struct UpdateDeploymentStatusRequest](#struct-UpdateDeploymentStatusRequest)

## Public Items

### struct CreateDeploymentRequest

#### Definition

```rust
pub struct CreateDeploymentRequest {
    pub app_id: i64,
    pub build_id: i64,
    pub version: String,
    pub deployment_strategy: String,
    pub previous_deployment_id: Option<i64>,
    pub canary_percentage: Option<i64>,
    pub environment_variables: Option<serde_json::Value>,
    pub annotations: Option<serde_json::Value>,
    pub labels: Option<serde_json::Value>,
}
```

#### Documentation

Request body for creating a deployment.

### struct UpdateDeploymentStatusRequest

#### Definition

```rust
pub struct UpdateDeploymentStatusRequest {
    pub status: String,
    pub error_message: Option<String>,
```

#### Documentation

Request body for updating a deployment's status.

