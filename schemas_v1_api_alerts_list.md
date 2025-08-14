# list (src/schemas/v1/api/alerts)

Path: `src/schemas/v1/api/alerts/list.rs`

## Table of Contents

* [async fn list_alerts](#async-fn-list_alerts)

## Public Items

### async fn list_alerts

#### Definition

```rust
pub async fn list_alerts(
    platform_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    status: Option<String>,
    severity: Option<String>,
    org_id: Option<i64>,
    app_id: Option<i64>,
    service: Option<String>,
    from_date: Option<String>,
    to_date: Option<String>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get a paginated list of alerts with filtering options

