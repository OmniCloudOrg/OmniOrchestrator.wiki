# metrics (src/api/v1)

Path: `src/api/v1/metrics.rs`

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
    let instance_id = instance_id.or(Some(0)); // Set to 0 (or null equivalent) if blank
    let metrics = db::metrics::get_metrics_by_app_id(pool, instance_id)
        .await
        .unwrap();

    Json(metrics)
}

#[get("/metrics")]
pub async fn get_metrics(pool: &State<sqlx::Pool<MySql>>) -> Json<Vec<tables::Metric>> {
    let metrics = db::metrics::get_metrics_by_app_id(pool, None)
        .await
        .unwrap();

    Json(metrics)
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

    Json(metrics)
    // ... function body
}
```

