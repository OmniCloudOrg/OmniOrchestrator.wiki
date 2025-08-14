# org_alerts (src/schemas/v1/api/alerts)

Path: `src/schemas/v1/api/alerts/org_alerts.rs`

## Table of Contents

* [async fn get_org_active_alerts](#async-fn-get_org_active_alerts)
* [async fn get_org_alert_stats](#async-fn-get_org_alert_stats)

## Public Items

### async fn get_org_active_alerts

#### Definition

```rust
pub async fn get_org_active_alerts(
    platform_id: i64,
    org_id: i64,
    limit: Option<i64>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get active alerts for an organization

### async fn get_org_alert_stats

#### Definition

```rust
pub async fn get_org_alert_stats(
    platform_id: i64,
    org_id: i64,
    days: Option<i64>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get alert statistics for an organization

