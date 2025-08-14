# delete (src/schemas/v1/api/deployments)

Path: `src/schemas/v1/api/deployments/delete.rs`

## Table of Contents

* [async fn delete_deployment](#async-fn-delete_deployment)

## Public Items

### async fn delete_deployment

#### Definition

```rust
pub async fn delete_deployment(
    platform_id: i64,
    deployment_id: i64,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Delete a specific deployment.

