# get (src/schemas/v1/api/builds)

Path: `src/schemas/v1/api/builds/get.rs`

## Table of Contents

* [async fn get_build](#async-fn-get_build)

## Public Items

### async fn get_build

#### Definition

```rust
pub async fn get_build(
    platform_id: i64,
    build_id: i64,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Build>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get a specific build by ID.

