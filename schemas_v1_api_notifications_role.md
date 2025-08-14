# role (src/schemas/v1/api/notifications)

Path: `src/schemas/v1/api/notifications/role.rs`

## Table of Contents

* [async fn list_role_notifications](#async-fn-list_role_notifications)
* [async fn create_role_notification](#async-fn-create_role_notification)

## Public Items

### async fn list_role_notifications

#### Definition

```rust
pub async fn list_role_notifications(
    platform_id: i64,
    role_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    user: User, // For authentication
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get a paginated list of role notifications

### async fn create_role_notification

#### Definition

```rust
pub async fn create_role_notification(
    platform_id: i64,
    notification_data: Json<CreateRoleNotificationRequest>,
    user: User, // For authentication
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Create a new notification for a role

