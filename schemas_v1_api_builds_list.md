# list (src/schemas/v1/api/builds)

Path: `src/schemas/v1/api/builds/list.rs`

## Table of Contents

* [async fn list_builds](#async-fn-list_builds)
* [async fn list_builds_for_app](#async-fn-list_builds_for_app)

## Public Items

### async fn list_builds

#### Definition

```rust
pub async fn list_builds(
    platform_id: i64,
    page: Option<u32>,
    per_page: Option<u32>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

List all builds with pagination support.

### async fn list_builds_for_app

#### Definition

```rust
pub async fn list_builds_for_app(
    platform_id: i64,
    app_id: i64,
    page: Option<u32>,
    per_page: Option<u32>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Vec<Build>>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

List builds for a specific application with pagination support.

