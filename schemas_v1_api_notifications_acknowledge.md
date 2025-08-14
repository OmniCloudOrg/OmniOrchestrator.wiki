# acknowledge (src/schemas/v1/api/notifications)

Path: `src/schemas/v1/api/notifications/acknowledge.rs`

## Table of Contents

* [async fn acknowledge_notification](#async-fn-acknowledge_notification)

## Public Items

### async fn acknowledge_notification

#### Definition

```rust
pub async fn acknowledge_notification(
    platform_id: i64,
    ack_data: Json<AcknowledgeNotificationRequest>,
    user: User, // For authentication
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Acknowledge a notification

