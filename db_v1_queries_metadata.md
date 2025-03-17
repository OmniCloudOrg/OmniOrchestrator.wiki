# metadata (src/db/v1/queries)

Path: `src/db/v1/queries/metadata.rs`

## Public API

### `pub async fn create_meta_table(pool: &Pool<MySql>) -> Result<()> `



### `pub async fn get_meta_value(pool: &Pool<MySql>, key: &str) -> Result<String> `



### `pub async fn set_meta_value(pool: &Pool<MySql>, key: &str, value: &str) -> Result<()> `



### `pub async fn meta_table_exists(pool: &Pool<MySql>) -> Result<bool> `



### `pub async fn cleanup_duplicate_keys(pool: &Pool<MySql>) -> Result<usize> `



### `pub async fn initialize_metadata_system(pool: &Pool<MySql>) -> Result<()> `



### `pub struct MetadataCache `
