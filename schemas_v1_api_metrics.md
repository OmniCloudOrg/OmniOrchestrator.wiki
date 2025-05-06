# metrics (src/schemas/v1/api)

Path: `src/schemas/v1/api/metrics.rs`

## Table of Contents

* [async fn get_metrics_by_app_id](#async-fn-get_metrics_by_app_id)
* [async fn get_metrics](#async-fn-get_metrics)

## Public Items

### async fn get_metrics_by_app_id

#### Definition

```rust
pub async fn get_metrics_by_app_id(
    pool: &State<sqlx::Pool<MySql>>,
    instance_id: Option<i64>,
) -> Json<Vec<tables::Metric>> {
    // ... function body
}
```

### async fn get_metrics

#### Definition

```rust
pub async fn get_metrics(pool: &State<sqlx::Pool<MySql>>) -> Json<Vec<tables::Metric>> {
    let metrics = db::metrics::get_metrics_by_app_id(pool, None)
        .await
        .unwrap();
```

