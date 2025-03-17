# permission (src/db/v1/queries)

Path: `src/db/v1/queries/permission.rs`

## Public API

### `pub async fn list_roles(pool: &Pool<MySql>) -> anyhow::Result<Vec<Role>> `



### `pub async fn get_role_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Role> `



### `pub async fn create_role(`



### `pub async fn update_role(`



### `pub async fn delete_role(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> `



### `pub async fn list_permissions(pool: &Pool<MySql>) -> anyhow::Result<Vec<Permission>> `



### `pub async fn get_permission_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Permission> `



### `pub async fn create_permission(`



### `pub async fn update_permission(`



### `pub async fn delete_permission(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> `



### `pub async fn assign_permission_to_role(`



### `pub async fn remove_permission_from_role(`



### `pub async fn get_role_permissions(`



### `pub async fn assign_role_to_user(`



### `pub async fn remove_role_from_user(`



### `pub async fn get_user_roles(pool: &Pool<MySql>, user_id: i64) -> anyhow::Result<Vec<Role>> `



### `pub async fn get_user_permissions(`
