# deployments (src/schemas/v1/api)

Path: `src/schemas/v1/api/deployments.rs`

## Table of Contents

* [struct CreateDeploymentRequest](#struct-CreateDeploymentRequest)
* [struct UpdateDeploymentStatusRequest](#struct-UpdateDeploymentStatusRequest)
* [async fn list_deployments](#async-fn-list_deployments)
* [async fn count_deployments](#async-fn-count_deployments)
* [async fn get_deployment](#async-fn-get_deployment)
* [async fn list_app_deployments](#async-fn-list_app_deployments)
* [async fn create_deployment](#async-fn-create_deployment)
* [async fn update_deployment_status](#async-fn-update_deployment_status)
* [async fn delete_deployment](#async-fn-delete_deployment)

## Public Items

### struct CreateDeploymentRequest

#### Definition

```rust
pub struct CreateDeploymentRequest {
    /// ID of the application being deployed
    app_id: i64,
    /// ID of the build being deployed
    build_id: i64,
    /// Version tag for this deployment
    version: String,
    /// Strategy for deployment (e.g., "rolling", "blue-green")
    deployment_strategy: String,
    /// Optional ID of the previous deployment
    previous_deployment_id: Option<i64>,
    /// Percentage of traffic for canary deployments
    canary_percentage: Option<i64>,
    /// Environment variables for the deployment
    environment_variables: Option<serde_json::Value>,
    /// Annotations for the deployment
    annotations: Option<serde_json::Value>,
    /// Labels for the deployment
    labels: Option<serde_json::Value>,
}
```

#### Documentation

Request data for creating a new deployment.

### struct UpdateDeploymentStatusRequest

#### Definition

```rust
pub struct UpdateDeploymentStatusRequest {
    /// New status for the deployment
    status: String,
    /// Optional error message if the deployment failed
    error_message: Option<String>,
}
```

#### Documentation

Request data for updating a deployment's status.

### async fn list_deployments

#### Definition

```rust
pub async fn list_deployments(
    page: Option<i64>,
    per_page: Option<i64>,
    pool: &State<sqlx::Pool<MySql>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

List all deployments with pagination support.

### async fn count_deployments

#### Definition

```rust
pub async fn count_deployments(pool: &State<sqlx::Pool<MySql>>) -> Json<i64> {
    let count = db::deployment::count_deployments(pool).await.unwrap();
```

#### Documentation

Count the total number of deployments.

### async fn get_deployment

#### Definition

```rust
pub async fn get_deployment(deployment_id: i64, pool: &State<sqlx::Pool<MySql>>) -> Option<Json<Deployment>> {
    let deployment_result = db::deployment::get_deployment_by_id(pool, deployment_id).await;
```

#### Documentation

Get a specific deployment by ID.

### async fn list_app_deployments

#### Definition

```rust
pub async fn list_app_deployments(
    app_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    pool: &State<sqlx::Pool<MySql>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

List all deployments for a specific application with pagination.

### async fn create_deployment

#### Definition

```rust
pub async fn create_deployment(
    deployment_request: Json<CreateDeploymentRequest>,
    pool: &State<sqlx::Pool<MySql>>,
) -> Json<Deployment> {
    // ... function body
}
```

#### Documentation

Create a new deployment.

### async fn update_deployment_status

#### Definition

```rust
pub async fn update_deployment_status(
    deployment_id: i64,
    status_request: Json<UpdateDeploymentStatusRequest>,
    pool: &State<sqlx::Pool<MySql>>,
) -> Result<Json<Deployment>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Update a deployment's status.

### async fn delete_deployment

#### Definition

```rust
pub async fn delete_deployment(
    deployment_id: i64,
    pool: &State<sqlx::Pool<MySql>>,
) -> Result<Json<Value>, (Status, String)> {
    // ... function body
}
```

#### Documentation

Delete a specific deployment.

