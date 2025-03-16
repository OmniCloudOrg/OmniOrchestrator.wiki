# audit_log (src/db/v1/queries)

Path: `src/db/v1/queries/audit_log.rs`

## Table of Contents

* [async fn create_audit_log](#async-fn-create_audit_log)
* [async fn list_audit_logs_paginated](#async-fn-list_audit_logs_paginated)
* [async fn get_audit_logs_by_resource](#async-fn-get_audit_logs_by_resource)
* [async fn get_user_audit_logs](#async-fn-get_user_audit_logs)
* [async fn get_org_audit_logs](#async-fn-get_org_audit_logs)

# Public Items

## async fn create_audit_log

```rust
pub async fn create_audit_log(
    pool: &Pool<MySql>,
    user_id: Option<i64>,
    org_id: Option<i64>,
    action: &str,
    resource_type: &str,
    resource_id: Option<String>,
) -> anyhow::Result<AuditLog> {
```

// Log a system maintenance action
create_audit_log(
    &pool,
    None,
    None,
    "maintenance",
    "system",
    None
).await?;
```

## async fn list_audit_logs_paginated

```rust
pub async fn list_audit_logs_paginated(
    pool: &Pool<MySql>,
    limit: i64,
    page: i64,
) -> anyhow::Result<Vec<AuditLog>> {
```

The page parameter in this function represents the page number, not the offset value.
The actual offset is calculated internally as `page * limit`.

## async fn get_audit_logs_by_resource

```rust
pub async fn get_audit_logs_by_resource(
    pool: &Pool<MySql>,
    resource_type: &str,
    resource_id: &str,
    limit: i64,
) -> anyhow::Result<Vec<AuditLog>> {
```

```
// Get the most recent 20 actions on an application
let app_history = get_audit_logs_by_resource(
    &pool, 
    "app", 
    &app_id.to_string(), 
    20
).await?;
```

## async fn get_user_audit_logs

```rust
pub async fn get_user_audit_logs(
    pool: &Pool<MySql>,
    user_id: i64,
    limit: i64,
) -> anyhow::Result<Vec<AuditLog>> {
```

Results are ordered by creation time in descending order, so the most
recent actions appear first in the returned list.

## async fn get_org_audit_logs

```rust
pub async fn get_org_audit_logs(
    pool: &Pool<MySql>,
    org_id: i64,
    limit: i64,
) -> anyhow::Result<Vec<AuditLog>> {
```

This function retrieves all actions associated with the organization,
regardless of which user performed them. This includes system actions
that affect the organization but weren't initiated by a specific user.

