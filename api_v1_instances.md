# instances (src/api/v1)

Path: `src/api/v1/instances.rs`

## Public API

### `pub async fn list_instances(pool: &State<sqlx::Pool<MySql>>, app_id: i64) -> Json<Vec<Instance>> `



### `pub async fn get_instance(pool: &State<sqlx::Pool<MySql>>, instance_id: i64) -> Json<Instance> `
