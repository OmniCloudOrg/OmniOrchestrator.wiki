# analysis (src/schemas/v1/api/cost)

Path: `src/schemas/v1/api/cost/analysis.rs`

## Table of Contents

* [async fn analyze_costs_by_dimension](#async-fn-analyze_costs_by_dimension)
* [async fn analyze_cost_over_time](#async-fn-analyze_cost_over_time)

## Public Items

### async fn analyze_costs_by_dimension

#### Definition

```rust
pub async fn analyze_costs_by_dimension(
    platform_id: i64,
    request: Json<CostAnalysisByDimensionRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Vec<(String, f64)>>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get cost analysis by dimension (app, provider, resource_type, etc.)

### async fn analyze_cost_over_time

#### Definition

```rust
pub async fn analyze_cost_over_time(
    platform_id: i64,
    request: Json<CostOverTimeRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Vec<(DateTime<Utc>, f64)>>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get application cost over time

