# projections (src/schemas/v1/api/cost)

Path: `src/schemas/v1/api/cost/projections.rs`

## Table of Contents

* [async fn list_cost_projections](#async-fn-list_cost_projections)
* [async fn get_cost_projection](#async-fn-get_cost_projection)
* [async fn create_cost_projection](#async-fn-create_cost_projection)
* [async fn delete_cost_projection](#async-fn-delete_cost_projection)

## Public Items

### async fn list_cost_projections

#### Definition

```rust
pub async fn list_cost_projections(
    platform_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

List all cost projections with pagination support.

### async fn get_cost_projection

#### Definition

```rust
pub async fn get_cost_projection(
    platform_id: i64,
    id: i64,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<CostProjection>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get a specific cost projection by ID.

### async fn create_cost_projection

#### Definition

```rust
pub async fn create_cost_projection(
    platform_id: i64,
    request: Json<CreateCostProjectionRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<CostProjection>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Create a new cost projection.

### async fn delete_cost_projection

#### Definition

```rust
pub async fn delete_cost_projection(
    platform_id: i64,
    id: i64,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Delete a cost projection.

