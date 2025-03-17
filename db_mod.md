# mod (src/db)

Path: `src/db/mod.rs`

## Public API

### `pub mod utils;`



### `pub mod v1;`



### `pub use v1::tables;`



### `pub async fn init_schema(version: i64, pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> `



### `pub async fn sample_data(pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> `
