# list (src/schemas/v1/api/apps)

Path: `src/schemas/v1/api/apps/list.rs`

## Table of Contents

* [async fn list_apps](#async-fn-list_apps)
* [async fn count_apps](#async-fn-count_apps)

## Public Items

### async fn list_apps

#### Definition

```rust
pub async fn list_apps(
    platform_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

List all applications with pagination support. 

##### Arguments

* `platform_id` - Platform identifier
* `page` - Required page number for pagination
* `per_page` - Required number of items per page
* `db_manager` - Database manager for accessing platform-specific pools
 

##### Returns

 A JSON array of applications or an error if pagination parameters are missing

### async fn count_apps

#### Definition

```rust
pub async fn count_apps(
    platform_id: i64,
    db_manager: &State<Arc<DatabaseManager>>
) -> Result<Json<i64>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Count the total number of applications.

