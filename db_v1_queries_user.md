# user (src/db/v1/queries)

Path: `src/db/v1/queries/user.rs`

## Public API

### `pub async fn list_users(pool: &Pool<MySql>) -> anyhow::Result<Vec<User>> `



### `pub async fn get_user_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<User> `



### `pub async fn get_user_by_email(pool: &Pool<MySql>, email: &str) -> anyhow::Result<User> `



### `pub async fn create_user(`



### `pub async fn update_user(`



### `pub async fn delete_user(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> `



### `pub async fn login_user(`
