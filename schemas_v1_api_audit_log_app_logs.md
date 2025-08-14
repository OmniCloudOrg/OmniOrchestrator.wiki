# app_logs (src/schemas/v1/api/audit_log)

Path: `src/schemas/v1/api/audit_log/app_logs.rs`

## Table of Contents

* [async fn list_audit_logs_for_app](#async-fn-list_audit_logs_for_app)

## Public Items

### async fn list_audit_logs_for_app

#### Definition

```rust
pub async fn list_audit_logs_for_app(
    platform_id: i64,
    app_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

List all audit log entries for a given app_id with pagination support.

