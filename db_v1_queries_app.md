# app (src/db/v1/queries)

Path: `src/db/v1/queries/app.rs`

## Table of Contents

* [async fn list_apps](#async-fn-list_apps)
* [async fn get_app_by_id](#async-fn-get_app_by_id)
* [async fn get_apps_by_org](#async-fn-get_apps_by_org)
* [async fn create_app](#async-fn-create_app)
* [async fn update_app](#async-fn-update_app)
* [async fn delete_app](#async-fn-delete_app)
* [async fn set_maintenance_mode](#async-fn-set_maintenance_mode)

# Public Items

## async fn list_apps

```rust
pub async fn list_apps(pool: &Pool<MySql>, page: i64, per_page: i64) -> anyhow::Result<Vec<App>> {
```

```
let apps = list_apps(&pool, 0, 10).await?; // Get first 10 apps
```

## async fn get_app_by_id

```rust
pub async fn get_app_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<App> {
```

Returns an error if no application with the given ID exists or if a database
error occurs during the query execution.

## async fn get_apps_by_org

```rust
pub async fn get_apps_by_org(pool: &Pool<MySql>, org_id: i64) -> anyhow::Result<Vec<App>> {
```

This function will return an empty vector if the organization exists but has no applications.

## async fn create_app

```rust
pub async fn create_app(
    pool: &Pool<MySql>,
    name: &str,
    org_id: i64,
    git_repo: Option<&str>,
    git_branch: Option<&str>,
    container_image_url: Option<&str>,
    region_id: Option<i64>,
) -> anyhow::Result<App> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn update_app

```rust
pub async fn update_app(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    git_repo: Option<&str>,
    git_branch: Option<&str>,
    container_image_url: Option<&str>,
    region_id: Option<i64>,
    maintenance_mode: Option<bool>,
) -> anyhow::Result<App> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn delete_app

```rust
pub async fn delete_app(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
```

This function does not verify if the application exists before attempting deletion.
If the application does not exist, the operation will still succeed (as far as SQL is concerned),
but no rows will be affected.

## async fn set_maintenance_mode

```rust
pub async fn set_maintenance_mode(
    pool: &Pool<MySql>,
    id: i64,
    maintenance_mode: bool,
) -> anyhow::Result<App> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

