# audit_log (src/api/v1)

Path: `src/api/v1/audit_log.rs`

## Module Documentation

Audit log management module for tracking user actions.

This module provides a REST API for managing audit logs, including:
- Creating new audit log entries
- Listing audit logs with pagination support

## Table of Contents

* [async fn create_audit_log](#async-fn-create_audit_log)
* [async fn list_audit_logs](#async-fn-list_audit_logs)
* [async fn list_audit_logs_for_app](#async-fn-list_audit_logs_for_app)

## Public Items

### async fn create_audit_log

#### Definition

```rust
pub async fn create_audit_log(
    pool: &State<sqlx::Pool<MySql>>,
    audit_log: Json<crate::db::v1::tables::AuditLog>,
) -> Json<crate::db::v1::tables::AuditLog> {
    // ... function body
}
```

#### Documentation

Creates a new audit log entry in the system.  This endpoint records an action performed by a user on a specific resource, which is useful for compliance, security monitoring, and troubleshooting. 

##### Arguments

* `pool` - Database connection pool
* `audit_log` - JSON data containing audit log details
 

##### Returns

 The newly created audit log entry with server-generated fields (like ID and timestamps)

### async fn list_audit_logs

#### Definition

```rust
pub async fn list_audit_logs(
    pool: &State<sqlx::Pool<MySql>>,
    page: Option<u32>,
    per_page: Option<u32>,
) -> Json<serde_json::Value> {
    // ... function body
}
```

#### Documentation

List audit log entries with pagination support.  This endpoint retrieves a paginated list of audit log entries, allowing administrators to review user actions within the system. 

##### Arguments

* `pool` - Database connection pool
* `page` - Optional page number for pagination (defaults to 1)
* `per_page` - Optional number of items per page (defaults to 10)
 

##### Returns

 A JSON array of audit log entries

### async fn list_audit_logs_for_app

#### Definition

```rust
pub async fn list_audit_logs_for_app(
    pool: &State<sqlx::Pool<MySql>>,
    app_id: Option<i64>,
    page: Option<i64>,
    per_page: Option<i64>,
) -> Json<serde_json::Value> {
    // ... function body
}
```

#### Documentation

List all audit log entries for a given app_id with pagination support.

