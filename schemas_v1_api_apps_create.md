# create (src/schemas/v1/api/apps)

Path: `src/schemas/v1/api/apps/create.rs`

## Table of Contents

* [async fn create_app](#async-fn-create_app)

## Public Items

### async fn create_app

#### Definition

```rust
pub async fn create_app(
    platform_id: i64,
    app_request: Json<CreateAppRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<App>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Create a new application. 

##### Arguments

* `platform_id` - Platform identifier
* `app_request` - JSON data containing application details
* `db_manager` - Database manager for accessing platform-specific pools
 

##### Returns

 The newly created application

