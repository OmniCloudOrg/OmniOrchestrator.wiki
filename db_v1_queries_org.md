# org (src/db/v1/queries)

Path: `src/db/v1/queries/org.rs`

## Public API

### `pub async fn list_orgs(pool: &Pool<MySql>) -> anyhow::Result<Vec<Org>> `



### `pub async fn get_org_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Org> `



### `pub async fn create_org(pool: &Pool<MySql>, name: &str) -> anyhow::Result<Org> `



### `pub async fn update_org(pool: &Pool<MySql>, id: i64, name: &str) -> anyhow::Result<Org> `



### `pub async fn delete_org(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> `



### `pub async fn add_org_member(`



### `pub async fn remove_org_member(`



### `pub async fn update_org_member_role(`
