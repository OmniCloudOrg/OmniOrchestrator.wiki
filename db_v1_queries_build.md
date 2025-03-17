# build (src/db/v1/queries)

Path: `src/db/v1/queries/build.rs`

## Public API

### `pub async fn list_builds_paginated(`



### `pub async fn list_builds_for_app_paginated(`



### `pub async fn get_build_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Build> `



### `pub async fn create_build(`



### `pub async fn update_build(`



### `pub async fn delete_build(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> `



### `pub async fn delete_builds_for_app(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<()> `
