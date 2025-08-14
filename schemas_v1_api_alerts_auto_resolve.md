# auto_resolve (src/schemas/v1/api/alerts)

Path: `src/schemas/v1/api/alerts/auto_resolve.rs`

## Table of Contents

* [async fn auto_resolve_old_alerts](#async-fn-auto_resolve_old_alerts)

## Public Items

### async fn auto_resolve_old_alerts

#### Definition

```rust
pub async fn auto_resolve_old_alerts(
    platform_id: i64,
    days_threshold: Option<i64>,
    severity_level: Option<Vec<String>>, // Can provide multiple severity levels
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Auto-resolve old alerts

