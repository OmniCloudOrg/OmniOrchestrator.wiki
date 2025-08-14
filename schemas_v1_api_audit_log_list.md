# list (src/schemas/v1/api/audit_log)

Path: `src/schemas/v1/api/audit_log/list.rs`

## Table of Contents

* [async fn list_audit_logs](#async-fn-list_audit_logs)

## Public Items

### async fn list_audit_logs

#### Definition

```rust
pub async fn list_audit_logs(
    platform_id: i64,
    page: Option<u32>,
    per_page: Option<u32>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

List audit log entries with pagination support.

