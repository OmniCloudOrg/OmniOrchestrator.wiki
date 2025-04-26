# notifications (src/api/v1)

Path: `src/api/v1/notifications.rs`

## Module Documentation

Notification management module for handling CRUD operations on notifications.

This module provides functionality to create, read, update, and delete
notifications in the system. It includes endpoints for managing both
user notifications and role-based notifications.

## Table of Contents

* [struct CreateUserNotificationRequest](#struct-CreateUserNotificationRequest)
* [struct CreateRoleNotificationRequest](#struct-CreateRoleNotificationRequest)
* [struct AcknowledgeNotificationRequest](#struct-AcknowledgeNotificationRequest)
* [async fn list_user_notifications](#async-fn-list_user_notifications)
* [async fn count_unread_user_notifications](#async-fn-count_unread_user_notifications)
* [async fn get_user_notification_by_id](#async-fn-get_user_notification_by_id)
* [async fn create_user_notification](#async-fn-create_user_notification)
* [async fn mark_user_notification_as_read](#async-fn-mark_user_notification_as_read)
* [async fn mark_all_user_notifications_as_read](#async-fn-mark_all_user_notifications_as_read)
* [async fn delete_user_notification](#async-fn-delete_user_notification)
* [async fn delete_read_user_notifications](#async-fn-delete_read_user_notifications)
* [async fn list_role_notifications](#async-fn-list_role_notifications)
* [async fn create_role_notification](#async-fn-create_role_notification)
* [async fn acknowledge_notification](#async-fn-acknowledge_notification)
* [async fn get_all_user_notifications_with_count](#async-fn-get_all_user_notifications_with_count)

## Public Items

### struct CreateUserNotificationRequest

#### Definition

```rust
pub struct CreateUserNotificationRequest {
    pub message: String,
    pub notification_type: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub org_id: Option<i64>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub app_id: Option<i64>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub importance: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub action_url: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub action_label: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub expires_at: Option<DateTime<Utc>>,
}
```

### struct CreateRoleNotificationRequest

#### Definition

```rust
pub struct CreateRoleNotificationRequest {
    pub role_id: i64,
    pub message: String,
    pub notification_type: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub org_id: Option<i64>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub app_id: Option<i64>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub importance: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub action_url: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub action_label: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub expires_at: Option<DateTime<Utc>>,
}
```

### struct AcknowledgeNotificationRequest

#### Definition

```rust
pub struct AcknowledgeNotificationRequest {
    #[serde(skip_serializing_if = "Option::is_none")]
    pub notification_id: Option<i64>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub role_notification_id: Option<i64>,
}
```

### async fn list_user_notifications

#### Definition

```rust
pub async fn list_user_notifications(
    user_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    include_read: Option<bool>,
    user: User, // For authentication
    pool: &State<sqlx::MySqlPool>,
) -> Result<Value, Status> {
    // Authorization - only allow users to see their own notifications
    // or administrators to see others' notifications
    if user.id != user_id && !user.roles.contains(&"admin".to_string()) {
        return Err(Status::Forbidden);
    }

    // Default pagination parameters
    let page = page.unwrap_or(0);
    let per_page = per_page.unwrap_or(20);
    let include_read = include_read.unwrap_or(false);

    let notifications = db::notification::list_user_notifications(
        pool,
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Get a paginated list of notifications for a user

### async fn count_unread_user_notifications

#### Definition

```rust
pub async fn count_unread_user_notifications(
    user_id: i64,
    user: User, // For authentication
    pool: &State<sqlx::MySqlPool>,
) -> Result<Value, Status> {
    // Authorization - only allow users to see their own count
    // or administrators to see others' counts
    if user.id != user_id && !user.roles.contains(&"admin".to_string()) {
        return Err(Status::Forbidden);
    }

    let count = db::notification::count_unread_user_notifications(
        pool,
        user_id,
    ).await.map_err(|e| {
        log::error!("Failed to count unread notifications: {}", e);
        Status::InternalServerError
    })?;

    Ok(json!({ "unread_count": count }))
}
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Count unread notifications for a user (for badges)

### async fn get_user_notification_by_id

#### Definition

```rust
pub async fn get_user_notification_by_id(
    id: i64,
    user: User, // For authentication
    pool: &State<sqlx::MySqlPool>,
) -> Result<Value, Status> {
    let notification = db::notification::get_user_notification_by_id(
        pool,
        id,
    ).await.map_err(|e| {
        log::error!("Failed to fetch notification: {}", e);
        if e.to_string().contains("no rows") {
            Status::NotFound
        } else {
            Status::InternalServerError
        }
    })?;

    // Authorization - only allow users to see their own notifications
    // or administrators to see others' notifications
    if notification.user_id != user.id && !user.roles.contains(&"admin".to_string()) {
        return Err(Status::Forbidden);
    // ... function body
}
```

#### Documentation

Get a specific notification by ID

### async fn create_user_notification

#### Definition

```rust
pub async fn create_user_notification(
    notification_data: Json<CreateUserNotificationRequest>,
    user: User, // For authentication
    pool: &State<sqlx::MySqlPool>,
) -> Result<Value, Status> {
    // Only administrators and certain roles can create notifications
    if !user.roles.contains(&"admin".to_string()) && !user.roles.contains(&"notifier".to_string()) {
        return Err(Status::Forbidden);
    }

    let data = notification_data.into_inner();
    
    // Target user ID would normally come from the request
    // For this example, we're using the authenticated user's ID
    let target_user_id = user.id;

    let notification = db::notification::create_user_notification(
        pool,
        target_user_id,
        &data.message,
        &data.notification_type,
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Create a new notification for a user

### async fn mark_user_notification_as_read

#### Definition

```rust
pub async fn mark_user_notification_as_read(
    id: i64,
    user: User, // For authentication
    pool: &State<sqlx::MySqlPool>,
) -> Result<Value, Status> {
    // First, get the notification to check ownership
    let notification = db::notification::get_user_notification_by_id(
        pool,
        id,
    ).await.map_err(|e| {
        log::error!("Failed to fetch notification: {}", e);
        if e.to_string().contains("no rows") {
            Status::NotFound
        } else {
            Status::InternalServerError
        }
    })?;

    // Authorization - only allow users to mark their own notifications as read
    // or administrators to mark others' notifications
    if notification.user_id != user.id && !user.roles.contains(&"admin".to_string()) {
    // ... function body
}
```

#### Documentation

Mark a notification as read

### async fn mark_all_user_notifications_as_read

#### Definition

```rust
pub async fn mark_all_user_notifications_as_read(
    user_id: i64,
    user: User, // For authentication
    pool: &State<sqlx::MySqlPool>,
) -> Result<Value, Status> {
    // Authorization - only allow users to mark their own notifications as read
    // or administrators to mark others' notifications
    if user.id != user_id && !user.roles.contains(&"admin".to_string()) {
        return Err(Status::Forbidden);
    }

    db::notification::mark_all_user_notifications_as_read(
        pool,
        user_id,
    ).await.map_err(|e| {
        log::error!("Failed to mark all notifications as read: {}", e);
        Status::InternalServerError
    })?;

    Ok(json!({
        "message": "All notifications marked as read",
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Mark all notifications for a user as read

### async fn delete_user_notification

#### Definition

```rust
pub async fn delete_user_notification(
    id: i64,
    user: User, // For authentication
    pool: &State<sqlx::MySqlPool>,
) -> Result<Value, Status> {
    // First, get the notification to check ownership
    let notification = db::notification::get_user_notification_by_id(
        pool,
        id,
    ).await.map_err(|e| {
        log::error!("Failed to fetch notification: {}", e);
        if e.to_string().contains("no rows") {
            Status::NotFound
        } else {
            Status::InternalServerError
        }
    })?;

    // Authorization - only allow users to delete their own notifications
    // or administrators to delete others' notifications
    if notification.user_id != user.id && !user.roles.contains(&"admin".to_string()) {
    // ... function body
}
```

#### Documentation

Delete a notification

### async fn delete_read_user_notifications

#### Definition

```rust
pub async fn delete_read_user_notifications(
    user_id: i64,
    user: User, // For authentication
    pool: &State<sqlx::MySqlPool>,
) -> Result<Value, Status> {
    // Authorization - only allow users to delete their own notifications
    // or administrators to delete others' notifications
    if user.id != user_id && !user.roles.contains(&"admin".to_string()) {
        return Err(Status::Forbidden);
    }

    let count = db::notification::delete_read_user_notifications(
        pool,
        user_id,
    ).await.map_err(|e| {
        log::error!("Failed to delete read notifications: {}", e);
        Status::InternalServerError
    })?;

    Ok(json!({
        "message": "Read notifications deleted successfully",
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Delete all read notifications for a user

### async fn list_role_notifications

#### Definition

```rust
pub async fn list_role_notifications(
    role_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    user: User, // For authentication
    pool: &State<sqlx::MySqlPool>,
) -> Result<Value, Status> {
    // Authorization - only users with the role or administrators can view role notifications
    // This would require a check against user roles from your auth system
    if !user.roles.contains(&"admin".to_string()) {
        // In a real implementation, you'd check if the user has the specific role
        // For this example, we'll use a simplified check
        return Err(Status::Forbidden);
    }

    // Default pagination parameters
    let page = page.unwrap_or(0);
    let per_page = per_page.unwrap_or(20);

    let notifications = db::notification::list_role_notifications(
        pool,
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Get a paginated list of role notifications

### async fn create_role_notification

#### Definition

```rust
pub async fn create_role_notification(
    notification_data: Json<CreateRoleNotificationRequest>,
    user: User, // For authentication
    pool: &State<sqlx::MySqlPool>,
) -> Result<Value, Status> {
    // Only administrators and certain roles can create notifications
    if !user.roles.contains(&"admin".to_string()) && !user.roles.contains(&"notifier".to_string()) {
        return Err(Status::Forbidden);
    }

    let data = notification_data.into_inner();

    let notification = db::notification::create_role_notification(
        pool,
        data.role_id,
        &data.message,
        &data.notification_type,
        data.org_id,
        data.app_id,
        data.importance.as_deref(),
        data.action_url.as_deref(),
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Create a new notification for a role

### async fn acknowledge_notification

#### Definition

```rust
pub async fn acknowledge_notification(
    ack_data: Json<AcknowledgeNotificationRequest>,
    user: User, // For authentication
    pool: &State<sqlx::MySqlPool>,
) -> Result<Value, Status> {
    let data = ack_data.into_inner();

    // Validate input - either notification_id or role_notification_id must be provided
    if data.notification_id.is_none() && data.role_notification_id.is_none() {
        return Err(Status::BadRequest);
    }
    if data.notification_id.is_some() && data.role_notification_id.is_some() {
        return Err(Status::BadRequest);
    }

    // If it's a user notification, verify ownership
    if let Some(notification_id) = data.notification_id {
        let notification = db::notification::get_user_notification_by_id(
            pool,
            notification_id,
        ).await.map_err(|e| {
    // ... function body
}
```

#### Documentation

Acknowledge a notification

### async fn get_all_user_notifications_with_count

#### Definition

```rust
pub async fn get_all_user_notifications_with_count(
    user_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    user: User, // For authentication
    pool: &State<sqlx::MySqlPool>,
) -> Result<Value, Status> {
    // Authorization - only allow users to see their own notifications
    // or administrators to see others' notifications
    if user.id != user_id && !user.roles.contains(&"admin".to_string()) {
        return Err(Status::Forbidden);
    }

    // Default pagination parameters
    let page = page.unwrap_or(0);
    let per_page = per_page.unwrap_or(20);

    let notifications_with_count = db::notification::get_all_user_notifications_with_count(
        pool,
        user_id,
        page,
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Get all notifications for a user including role notifications

