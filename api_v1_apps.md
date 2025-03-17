# apps (src/api/v1)

Path: `src/api/v1/apps.rs`

## Table of Contents

* [struct Application](#struct-Application)
* [struct ScaleRequest](#struct-ScaleRequest)
* [struct AppStats](#struct-AppStats)
* [struct CreateAppRequest](#struct-CreateAppRequest)
* [struct UpdateAppRequest](#struct-UpdateAppRequest)
* [async fn list_apps](#async-fn-list_apps)
* [async fn get_app](#async-fn-get_app)
* [async fn create_app](#async-fn-create_app)
* [async fn update_app](#async-fn-update_app)
* [async fn get_app_stats](#async-fn-get_app_stats)
* [async fn start_app](#async-fn-start_app)
* [async fn stop_app](#async-fn-stop_app)
* [async fn scale_app](#async-fn-scale_app)
* [async fn delete_app](#async-fn-delete_app)
* [async fn release](#async-fn-release)

## Public Items

### struct Application

#### Definition

```rust
pub struct Application {
    id: String,
    name: String,
    owner: String,
    instances: i64,
    memory: i64, // in MB
    status: String,
    created_at: chrono::DateTime<chrono::Utc>,
    updated_at: chrono::DateTime<chrono::Utc>,
}
```

### struct ScaleRequest

#### Definition

```rust
pub struct ScaleRequest {
    instances: i32,
    memory: i32,
}
```

### struct AppStats

#### Definition

```rust
pub struct AppStats {
    cpu_usage: f64,
    memory_usage: i64,
    disk_usage: i64,
    requests_per_second: f64,
    response_time_ms: i64,
}
```

### struct CreateAppRequest

#### Definition

```rust
pub struct CreateAppRequest {
    name: String,
    memory: i64,
    instances: i64,
    org_id: i64,
}
```

### struct UpdateAppRequest

#### Definition

```rust
pub struct UpdateAppRequest {
    name: String,
    memory: i64,
    instances: i64,
    org_id: i64,
}
```

### async fn list_apps

#### Definition

```rust
pub async fn list_apps(
    page: i64,
    per_page: i64,
    pool: &State<sqlx::Pool<MySql>>,
) -> Json<Vec<App>> {
    // ... function body
}
```

### async fn get_app

#### Definition

```rust
pub async fn get_app(app_id: i64, pool: &State<sqlx::Pool<MySql>>) -> Option<Json<App>> {
    let app_result = db::app::get_app_by_id(pool, app_id).await;
```

### async fn create_app

#### Definition

```rust
pub async fn create_app(
    app_request: Json<CreateAppRequest>,
    pool: &State<sqlx::Pool<MySql>>,
) -> Json<App> {
    // ... function body
}
```

### async fn update_app

#### Definition

```rust
pub async fn update_app(
    app_request: Json<UpdateAppRequest>,
    pool: &State<sqlx::Pool<MySql>>,
    app_id: i64,
) -> Json<App> {
    // ... function body
}
```

### async fn get_app_stats

#### Definition

```rust
pub async fn get_app_stats(app_id: String, pool: &State<sqlx::Pool<MySql>>) -> Json<AppStats> {
    let app_stats = AppStats {
    // ... function body
}
```

### async fn start_app

#### Definition

```rust
pub async fn start_app(app_id: String) -> Option<Json<Application>> {
    todo!()
}

// Stop application
#[put("/apps/<app_id>/stop")]
pub async fn stop_app(app_id: String) -> Option<Json<Application>> {
    // ... function body
}
```

### async fn stop_app

#### Definition

```rust
pub async fn stop_app(app_id: String) -> Option<Json<Application>> {
    todo!()
}

// Scale application
#[put("/apps/<app_id>/scale", format = "json", data = "<scale>")]
pub async fn scale_app(app_id: String, scale: Json<ScaleRequest>) -> Option<Json<Application>> {
    // ... function body
}
```

### async fn scale_app

#### Definition

```rust
pub async fn scale_app(app_id: String, scale: Json<ScaleRequest>) -> Option<Json<Application>> {
    todo!()
}

// Delete application
#[delete("/apps/<app_id>")]
pub async fn delete_app(
    app_id: String,
    pool: &State<sqlx::Pool<MySql>>,
) -> Result<Json<Value>, (rocket::http::Status, String)> {
    // ... function body
}
```

### async fn delete_app

#### Definition

```rust
pub async fn delete_app(
    app_id: String,
    pool: &State<sqlx::Pool<MySql>>,
) -> Result<Json<Value>, (rocket::http::Status, String)> {
    // ... function body
}
```

### async fn release

#### Definition

```rust
pub async fn release(
    app_id: String,
    release_version: String,
    content_type: &ContentType,
    data: Data<'_>,
) -> Result<Status, Status> {
    // ... function body
}
```

