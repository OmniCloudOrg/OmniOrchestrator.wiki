# count (src/schemas/v1/api/instances)

Path: `src/schemas/v1/api/instances/count.rs`

## Table of Contents

* [async fn count_instances](#async-fn-count_instances)

## Public Items

### async fn count_instances

#### Definition

```rust
pub async fn count_instances(
    platform_id: i64,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Count all instances across all applications

