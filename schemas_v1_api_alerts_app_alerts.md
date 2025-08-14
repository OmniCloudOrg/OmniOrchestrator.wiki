# app_alerts (src/schemas/v1/api/alerts)

Path: `src/schemas/v1/api/alerts/app_alerts.rs`

## Table of Contents

* [async fn get_app_alerts](#async-fn-get_app_alerts)

## Public Items

### async fn get_app_alerts

#### Definition

```rust
pub async fn get_app_alerts(
    platform_id: i64,
    app_id: i64,
    limit: Option<i64>,
    include_resolved: Option<bool>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get alerts for a specific application

