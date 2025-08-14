# get (src/schemas/v1/api/alerts)

Path: `src/schemas/v1/api/alerts/get.rs`

## Table of Contents

* [async fn get_alert](#async-fn-get_alert)

## Public Items

### async fn get_alert

#### Definition

```rust
pub async fn get_alert(
    platform_id: i64,
    id: i64,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get details of a specific alert including related data

