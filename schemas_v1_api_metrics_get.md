# get (src/schemas/v1/api/metrics)

Path: `src/schemas/v1/api/metrics/get.rs`

## Table of Contents

* [async fn get_metrics_by_app_id](#async-fn-get_metrics_by_app_id)
* [async fn get_metrics](#async-fn-get_metrics)

## Public Items

### async fn get_metrics_by_app_id

#### Definition

```rust
pub async fn get_metrics_by_app_id(
    platform_id: i64,
    instance_id: Option<i64>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

### async fn get_metrics

#### Definition

```rust
pub async fn get_metrics(
    platform_id: i64,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

