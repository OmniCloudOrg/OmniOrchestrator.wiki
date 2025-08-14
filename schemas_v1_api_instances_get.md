# get (src/schemas/v1/api/instances)

Path: `src/schemas/v1/api/instances/get.rs`

## Table of Contents

* [async fn get_instance](#async-fn-get_instance)

## Public Items

### async fn get_instance

#### Definition

```rust
pub async fn get_instance(
    platform_id: i64,
    instance_id: i64,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Instance>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get an instance by ID

