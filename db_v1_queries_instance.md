# instance (src/db/v1/queries)

Path: `src/db/v1/queries/instance.rs`

## Public API

### `pub async fn list_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Instance>> `



### `pub async fn get_instance_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Instance> `



### `pub async fn create_instance(`



### `pub async fn update_instance_status(`



### `pub async fn delete_instance(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> `



### `pub async fn get_running_instances(`



### `pub async fn count_running_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<i64> `



### `pub async fn terminate_all_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<()> `
