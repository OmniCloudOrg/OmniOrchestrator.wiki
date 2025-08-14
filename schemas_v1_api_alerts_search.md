# search (src/schemas/v1/api/alerts)

Path: `src/schemas/v1/api/alerts/search.rs`

## Table of Contents

* [async fn search_alerts](#async-fn-search_alerts)

## Public Items

### async fn search_alerts

#### Definition

```rust
pub async fn search_alerts(
    platform_id: i64,
    query: String,
    org_id: Option<i64>,
    page: Option<i64>,
    per_page: Option<i64>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Search for alerts

