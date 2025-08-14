# update (src/schemas/v1/api/apps)

Path: `src/schemas/v1/api/apps/update.rs`

## Table of Contents

* [async fn update_app](#async-fn-update_app)

## Public Items

### async fn update_app

#### Definition

```rust
pub async fn update_app(
    platform_id: i64,
    app_request: Json<UpdateAppRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
    app_id: i64,
) -> Result<Json<App>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Update an existing application. 

##### Arguments

* `platform_id` - Platform identifier
* `app_request` - JSON data containing updated application details
* `db_manager` - Database manager for accessing platform-specific pools
* `app_id` - The ID of the application to update
 

##### Returns

 The updated application

