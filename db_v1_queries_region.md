# region (src/db/v1/queries)

Path: `src/db/v1/queries/region.rs`

## Public API

### `pub async fn list_regions(`



### `pub async fn get_region_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Region> `



### `pub async fn create_region(`



### `pub async fn update_region_status(`



### `pub async fn delete_region(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> `



### `pub async fn get_active_regions(pool: &Pool<MySql>) -> anyhow::Result<Vec<Region>> `
