# create (src/schemas/v1/api/audit_log)

Path: `src/schemas/v1/api/audit_log/create.rs`

## Table of Contents

* [async fn create_audit_log](#async-fn-create_audit_log)

## Public Items

### async fn create_audit_log

#### Definition

```rust
pub async fn create_audit_log(
    platform_id: i64,
    audit_log: Json<AuditLog>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<AuditLog>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Creates a new audit log entry in the system.

