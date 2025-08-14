# list (src/schemas/v1/api/instances)

Path: `src/schemas/v1/api/instances/list.rs`

## Table of Contents

* [async fn list_instances_by_region](#async-fn-list_instances_by_region)

## Public Items

### async fn list_instances_by_region

#### Definition

```rust
pub async fn list_instances_by_region(
    platform_id: i64,
    app_id: i64,
    region_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

List all instances by `region_id` and `app_id`

