# create (src/schemas/v1/api/deployments)

Path: `src/schemas/v1/api/deployments/create.rs`

## Table of Contents

* [async fn create_deployment](#async-fn-create_deployment)

## Public Items

### async fn create_deployment

#### Definition

```rust
pub async fn create_deployment(
    platform_id: i64,
    deployment_request: Json<CreateDeploymentRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Deployment>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Create a new deployment.

