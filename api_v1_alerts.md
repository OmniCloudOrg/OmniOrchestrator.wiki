# alerts (src/api/v1)

Path: `src/api/v1/alerts.rs`

## Module Documentation

Alert management module for handeling CRUD operations on alerts.

This module provides functionality to create, read, update, and delete
alerts in the system. It includes endpoints for managing alerts
associated with applications and organizations.

## Table of Contents

* [async fn list_alerts](#async-fn-list_alerts)

## Public Items

### async fn list_alerts

#### Definition

```rust
pub async fn list_alerts(
    page: i64,
    per_page: i64,
    pool: &State<sqlx::MySqlPool>,
) -> Result<Json<Vec<Alert>>, Status> {
    // ... function body
}
```

