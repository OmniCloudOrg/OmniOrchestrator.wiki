# deployment (src/db/v1/queries)

Path: `src/db/v1/queries/deployment.rs`

## Public API

### `pub async fn list_builds(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Build>> `



### `pub async fn get_build_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Build> `



### `pub async fn create_build(`



### `pub async fn update_build_status(`



### `pub async fn get_latest_successful_build(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Build> `



### `pub async fn delete_build(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> `



### `pub async fn get_app_builds(`



### `pub async fn list_deployments(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Deployment>> `



### `pub async fn get_deployment_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Deployment> `



### `pub async fn create_deployment(`



### `pub async fn update_deployment_status(`



### `pub async fn get_latest_deployment(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Deployment> `



### `pub async fn get_successful_deployments(`



### `pub async fn delete_deployment(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> `



### `pub async fn get_app_deployments(`



### `pub async fn get_deployment_with_build(`
