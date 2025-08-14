# get (src/schemas/v1/api/apps)

Path: `src/schemas/v1/api/apps/get.rs`

## Table of Contents

* [async fn get_app_with_instances](#async-fn-get_app_with_instances)
* [async fn get_app](#async-fn-get_app)
* [async fn get_app_stats](#async-fn-get_app_stats)

## Public Items

### async fn get_app_with_instances

#### Definition

```rust
pub async fn get_app_with_instances(
    db_manager: &State<Arc<DatabaseManager>>, 
    platform_id: i64,
    app_id: i64
) -> Result<Json<AppWithInstances>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get app with instances

### async fn get_app

#### Definition

```rust
pub async fn get_app(
    platform_id: i64,
    app_id: i64, 
    db_manager: &State<Arc<DatabaseManager>>
) -> Result<Json<App>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get a specific application by ID. 

##### Arguments

* `platform_id` - Platform identifier
* `app_id` - The ID of the application to retrieve
* `db_manager` - Database manager for accessing platform-specific pools
 

##### Returns

 The application if found, or None if not found

### async fn get_app_stats

#### Definition

```rust
pub async fn get_app_stats(
    platform_id: i64,
    app_id: String, 
    db_manager: &State<Arc<DatabaseManager>>
) -> Result<Json<AppStats>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get statistics for a specific application. 

##### Arguments

* `platform_id` - Platform identifier
* `app_id` - The ID of the application to get statistics for
* `db_manager` - Database manager for accessing platform-specific pools
 

##### Returns

 Statistics for the application

