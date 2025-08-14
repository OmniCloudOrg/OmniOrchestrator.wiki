# update (src/schemas/v1/api/deployments)

Path: `src/schemas/v1/api/deployments/update.rs`

## Table of Contents

* [async fn update_deployment_status](#async-fn-update_deployment_status)

## Public Items

### async fn update_deployment_status

#### Definition

```rust
pub async fn update_deployment_status(
    platform_id: i64,
    deployment_id: i64,
    status_request: Json<UpdateDeploymentStatusRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Deployment>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Update a deployment's status.

