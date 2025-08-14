# get (src/schemas/v1/api/deployments)

Path: `src/schemas/v1/api/deployments/get.rs`

## Table of Contents

* [async fn get_deployment](#async-fn-get_deployment)

## Public Items

### async fn get_deployment

#### Definition

```rust
pub async fn get_deployment(
    platform_id: i64,
    deployment_id: i64,
    db_manager: &State<Arc<DatabaseManager>>
) -> Result<Json<Deployment>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get a specific deployment by ID.

