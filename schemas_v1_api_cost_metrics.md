# metrics (src/schemas/v1/api/cost)

Path: `src/schemas/v1/api/cost/metrics.rs`

## Table of Contents

* [async fn list_cost_metrics](#async-fn-list_cost_metrics)
* [async fn get_cost_metric](#async-fn-get_cost_metric)
* [async fn create_cost_metric](#async-fn-create_cost_metric)
* [async fn delete_cost_metric](#async-fn-delete_cost_metric)

## Public Items

### async fn list_cost_metrics

#### Definition

```rust
pub async fn list_cost_metrics(
    platform_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    resource_type_id: Option<i32>,
    provider_id: Option<i64>,
    app_id: Option<i64>,
    start_date: Option<String>,
    end_date: Option<String>,
    billing_period: Option<String>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

List cost metrics with pagination and filtering support.

### async fn get_cost_metric

#### Definition

```rust
pub async fn get_cost_metric(
    platform_id: i64,
    id: i64,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<CostMetricWithType>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get a specific cost metric by ID.

### async fn create_cost_metric

#### Definition

```rust
pub async fn create_cost_metric(
    platform_id: i64,
    request: Json<CreateCostMetricRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<CostMetric>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Create a new cost metric.

### async fn delete_cost_metric

#### Definition

```rust
pub async fn delete_cost_metric(
    platform_id: i64,
    id: i64,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Delete a cost metric.

