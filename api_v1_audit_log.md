# audit_log (src/api/v1)

Path: `src/api/v1/audit_log.rs`

## Table of Contents

* [async fn create_audit_log](#create_audit_log)
* [async fn list_audit_logs](#list_audit_logs)

## Public Items

## All Public Items

### async fn create_audit_log

```rust
pub async fn create_audit_log(
    pool: &State<sqlx::Pool<MySql>>,
    audit_log: Json<crate::db::v1::tables::AuditLog>,
) -> Json<crate::db::v1::tables::AuditLog> {
    // ... implementation
}
```

### async fn list_audit_logs

```rust
pub async fn list_audit_logs(
    pool: &State<sqlx::Pool<MySql>>,
    page: Option<u32>,
    per_page: Option<u32>,
) -> Json<Vec<crate::db::v1::tables::AuditLog>> {
    // ... implementation
}
```

