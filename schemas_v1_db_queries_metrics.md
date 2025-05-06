# metrics (src/schemas/v1/db/queries)

Path: `src/schemas/v1/db/queries/metrics.rs`

## Table of Contents

* [async fn get_metrics_by_app_id](#async-fn-get_metrics_by_app_id)

## Public Items

### async fn get_metrics_by_app_id

#### Definition

```rust
pub async fn get_metrics_by_app_id(pool: &Pool<MySql>, app_id: Option<i64>) -> anyhow::Result<Vec<Metric>> {
    let query = if let Some(app_id) = app_id {
    // ... function body
}
```

