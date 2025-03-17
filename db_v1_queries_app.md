# app (src/db/v1/queries)

Path: `src/db/v1/queries/app.rs`

## Public API

### `pub async fn list_apps(pool: &Pool<MySql>, page: i64, per_page: i64) -> anyhow::Result<Vec<App>> `



### `pub async fn get_app_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<App> `



### `pub async fn get_apps_by_org(pool: &Pool<MySql>, org_id: i64) -> anyhow::Result<Vec<App>> `



### `pub async fn create_app(`



### `pub async fn update_app(`



### `pub async fn delete_app(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> `



### `pub async fn set_maintenance_mode(`
