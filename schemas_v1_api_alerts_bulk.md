# bulk (src/schemas/v1/api/alerts)

Path: `src/schemas/v1/api/alerts/bulk.rs`

## Table of Contents

* [async fn bulk_update_alert_status](#async-fn-bulk_update_alert_status)

## Public Items

### async fn bulk_update_alert_status

#### Definition

```rust
pub async fn bulk_update_alert_status(
    platform_id: i64,
    update_data: Json<BulkUpdateStatusRequest>,
    user: User, // Extract user from request guard
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Bulk update alert status

