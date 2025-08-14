# list (src/schemas/v1/api/deployments)

Path: `src/schemas/v1/api/deployments/list.rs`

## Table of Contents

* [async fn list_deployments](#async-fn-list_deployments)
* [async fn count_deployments](#async-fn-count_deployments)
* [async fn list_app_deployments](#async-fn-list_app_deployments)

## Public Items

### async fn list_deployments

#### Definition

```rust
pub async fn list_deployments(
    platform_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

List all deployments with pagination support.

### async fn count_deployments

#### Definition

```rust
pub async fn count_deployments(
    platform_id: i64,
    db_manager: &State<Arc<DatabaseManager>>
) -> Result<Json<i64>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Count the total number of deployments.

### async fn list_app_deployments

#### Definition

```rust
pub async fn list_app_deployments(
    platform_id: i64,
    app_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

List all deployments for a specific application with pagination.

