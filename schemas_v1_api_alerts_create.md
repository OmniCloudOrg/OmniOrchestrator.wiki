# create (src/schemas/v1/api/alerts)

Path: `src/schemas/v1/api/alerts/create.rs`

## Table of Contents

* [async fn create_alert](#async-fn-create_alert)

## Public Items

### async fn create_alert

#### Definition

```rust
pub async fn create_alert(
    platform_id: i64,
    alert_data: Json<CreateAlertRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Create a new alert

