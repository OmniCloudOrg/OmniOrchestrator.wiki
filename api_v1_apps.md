# apps (src/api/v1)

Path: `src/api/v1/apps.rs`

## Public Items

* `pub struct Application `
* `pub struct ScaleRequest `
* `pub struct AppStats `
* `pub struct CreateAppRequest `
* `pub struct UpdateAppRequest `
* `pub async fn list_apps`
* `pub async fn get_app`
* `pub async fn create_app`
* `pub async fn update_app`
* `pub async fn get_app_stats`
* `pub async fn start_app`
* `pub async fn stop_app`
* `pub async fn scale_app`
* `pub async fn delete_app`
* `pub async fn release`

## Public API Reference

### struct Application {
    id: String,
    name: Str...

```rust
pub struct Application { ... }
```

### struct ScaleRequest {
    instances: i32,
    memo...

```rust
pub struct ScaleRequest { ... }
```

### struct AppStats {
    cpu_usage: f64,
    memory_u...

```rust
pub struct AppStats { ... }
```

### struct CreateAppRequest {
    name: String,
    me...

```rust
pub struct CreateAppRequest { ... }
```

### struct UpdateAppRequest {
    name: String,
    me...

```rust
pub struct UpdateAppRequest { ... }
```

### pub async fn list_apps(

```rust
pub async fn list_apps(
```

### async fn get_app(app_id: i64, pool: &State<sqlx::P...

```rust
pub async fn get_app(app_id: i64, pool: &State<sqlx::Pool<MySql>>) -> Option<Json<App>> {
    let app_result = db::app::get_app_by_id(pool, app_id).await;
```

### pub async fn create_app(

```rust
pub async fn create_app(
```

### pub async fn update_app(

```rust
pub async fn update_app(
```

### async fn get_app_stats(app_id: String, pool: &Stat...

```rust
pub async fn get_app_stats(app_id: String, pool: &State<sqlx::Pool<MySql>>) -> Json<AppStats> {
    let app_stats = AppStats {
        cpu_usage: 0.0,
        memory_usage: 0,
        disk_usage: 0,
        requests_per_second: 0.0,
        response_time_ms: 0,
    };
```

### async fn start_app(app_id: String) -> Option<Json<...

```rust
pub async fn start_app(app_id: String) -> Option<Json<Application>> {
    todo!()
}
```

### async fn stop_app(app_id: String) -> Option<Json<A...

```rust
pub async fn stop_app(app_id: String) -> Option<Json<Application>> {
    todo!()
}
```

### async fn scale_app(app_id: String, scale: Json<Sca...

```rust
pub async fn scale_app(app_id: String, scale: Json<ScaleRequest>) -> Option<Json<Application>> {
    todo!()
}
```

### pub async fn delete_app(

```rust
pub async fn delete_app(
```

### pub async fn release(

```rust
pub async fn release(
```

