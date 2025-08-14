# control (src/schemas/v1/api/apps)

Path: `src/schemas/v1/api/apps/control.rs`

## Table of Contents

* [async fn start_app](#async-fn-start_app)
* [async fn stop_app](#async-fn-stop_app)
* [async fn scale_app](#async-fn-scale_app)

## Public Items

### async fn start_app

#### Definition

```rust
pub async fn start_app(
    platform_id: i64,
    app_id: String,
    db_manager: &State<Arc<DatabaseManager>>
) -> Result<Json<Application>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Start a specific application. 

##### Arguments

* `platform_id` - Platform identifier
* `app_id` - The ID of the application to start
* `db_manager` - Database manager for accessing platform-specific pools
 

##### Returns

 The updated application if found, or None if not found

### async fn stop_app

#### Definition

```rust
pub async fn stop_app(
    platform_id: i64,
    app_id: String,
    db_manager: &State<Arc<DatabaseManager>>
) -> Result<Json<Application>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Stop a specific application. 

##### Arguments

* `platform_id` - Platform identifier
* `app_id` - The ID of the application to stop
* `db_manager` - Database manager for accessing platform-specific pools
 

##### Returns

 The updated application if found, or None if not found

### async fn scale_app

#### Definition

```rust
pub async fn scale_app(
    platform_id: i64,
    app_id: String, 
    scale: Json<ScaleRequest>,
    db_manager: &State<Arc<DatabaseManager>>
) -> Result<Json<Application>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Scale a specific application. 

##### Arguments

* `platform_id` - Platform identifier
* `app_id` - The ID of the application to scale
* `scale` - JSON data containing scaling parameters
* `db_manager` - Database manager for accessing platform-specific pools
 

##### Returns

 The updated application if found, or None if not found

