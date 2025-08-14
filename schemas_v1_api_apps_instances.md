# instances (src/schemas/v1/api/apps)

Path: `src/schemas/v1/api/apps/instances.rs`

## Table of Contents

* [async fn list_instances](#async-fn-list_instances)

## Public Items

### async fn list_instances

#### Definition

```rust
pub async fn list_instances(
    platform_id: i64,
    app_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

