# apps (src/api/v1)

Path: `src/api/v1/apps.rs`

## Table of Contents

* [struct Application](#application)
* [struct ScaleRequest](#scalerequest)
* [struct AppStats](#appstats)
* [struct CreateAppRequest](#createapprequest)
* [struct UpdateAppRequest](#updateapprequest)
* [async fn list_apps](#list_apps)
* [async fn get_app](#get_app)
* [async fn create_app](#create_app)
* [async fn update_app](#update_app)
* [async fn get_app_stats](#get_app_stats)
* [async fn start_app](#start_app)
* [async fn stop_app](#stop_app)
* [async fn scale_app](#scale_app)
* [async fn delete_app](#delete_app)
* [async fn release](#release)

## Public Items

### struct Application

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

#### Fields/Variants

* `id: String`
* `name: String`
* `owner: String`
* `instances: i64`
* `memory: i64`
* `status: String`
* `created_at: chrono::DateTime<chrono::Utc>`
* `updated_at: chrono::DateTime<chrono::Utc>`

### struct ScaleRequest

```rust
pub struct ScaleRequest {
    instances: i32,
    memory: i32,
}
```

#### Fields/Variants

* `instances: i32`
* `memory: i32`

### struct AppStats

```rust
pub struct AppStats {
    cpu_usage: f64,
    memory_usage: i64,
    disk_usage: i64,
    requests_per_second: f64,
    response_time_ms: i64,
}
```

#### Fields/Variants

* `cpu_usage: f64`
* `memory_usage: i64`
* `disk_usage: i64`
* `requests_per_second: f64`
* `response_time_ms: i64`

### struct CreateAppRequest

```rust
pub struct CreateAppRequest {
    name: String,
    memory: i64,
    instances: i64,
    org_id: i64,
}
```

#### Fields/Variants

* `name: String`
* `memory: i64`
* `instances: i64`
* `org_id: i64`

### struct UpdateAppRequest

```rust
pub struct UpdateAppRequest {
    name: String,
    memory: i64,
    instances: i64,
    org_id: i64,
}
```

#### Fields/Variants

* `name: String`
* `memory: i64`
* `instances: i64`
* `org_id: i64`

### async fn list_apps

```rust
pub async fn list_apps(
    page: i64,
    per_page: i64,
    pool: &State<sqlx::Pool<MySql>>,
) -> Json<Vec<App>> {
    // ... implementation
}
```

### async fn get_app

```rust
pub async fn get_app(app_id: i64, pool: &State<sqlx::Pool<MySql>>) -> Option<Json<App>> {
    // ... implementation
}
```

### async fn create_app

```rust
pub async fn create_app(
    app_request: Json<CreateAppRequest>,
    pool: &State<sqlx::Pool<MySql>>,
) -> Json<App> {
    // ... implementation
}
```

### async fn update_app

```rust
pub async fn update_app(
    app_request: Json<UpdateAppRequest>,
    pool: &State<sqlx::Pool<MySql>>,
    app_id: i64,
) -> Json<App> {
    // ... implementation
}
```

### async fn get_app_stats

```rust
pub async fn get_app_stats(app_id: String, pool: &State<sqlx::Pool<MySql>>) -> Json<AppStats> {
    // ... implementation
}
```

### async fn start_app

```rust
pub async fn start_app(app_id: String) -> Option<Json<Application>> {
    // ... implementation
}
```

### async fn stop_app

```rust
pub async fn stop_app(app_id: String) -> Option<Json<Application>> {
    // ... implementation
}
```

### async fn scale_app

```rust
pub async fn scale_app(app_id: String, scale: Json<ScaleRequest>) -> Option<Json<Application>> {
    // ... implementation
}
```

### async fn delete_app

```rust
pub async fn delete_app(
    app_id: String,
    pool: &State<sqlx::Pool<MySql>>,
) -> Result<Json<Value>, (rocket::http::Status, String)> {
    // ... implementation
}
```

### async fn release

```rust
pub async fn release(
    app_id: String,
    release_version: String,
    content_type: &ContentType,
    data: Data<'_>,
) -> Result<Status, Status> {
    // ... implementation
}
```

