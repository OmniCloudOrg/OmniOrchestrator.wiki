# apps (src/api/v1)

Path: `src/api/v1/apps.rs`

## Public API

### `pub struct Application `



### `pub struct ScaleRequest `



### `pub struct AppStats `



### `pub struct CreateAppRequest `



### `pub struct UpdateAppRequest `



### `pub async fn list_apps(`



### `pub async fn get_app(app_id: i64, pool: &State<sqlx::Pool<MySql>>) -> Option<Json<App>> `



### `pub async fn create_app(`



### `pub async fn update_app(`



### `pub async fn get_app_stats(app_id: String, pool: &State<sqlx::Pool<MySql>>) -> Json<AppStats> `



### `pub async fn start_app(app_id: String) -> Option<Json<Application>> `



### `pub async fn stop_app(app_id: String) -> Option<Json<Application>> `



### `pub async fn scale_app(app_id: String, scale: Json<ScaleRequest>) -> Option<Json<Application>> `



### `pub async fn delete_app(`



### `pub async fn release(`
