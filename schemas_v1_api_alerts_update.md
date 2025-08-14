# update (src/schemas/v1/api/alerts)

Path: `src/schemas/v1/api/alerts/update.rs`

## Table of Contents

* [async fn update_alert_status](#async-fn-update_alert_status)

## Public Items

### async fn update_alert_status

#### Definition

```rust
pub async fn update_alert_status(
    platform_id: i64,
    id: i64,
    status_data: Json<UpdateAlertStatusRequest>,
    user: User, // Extract user from request guard
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Update an alert's status

