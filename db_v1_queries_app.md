# app (src/db/v1/queries)

Path: `src/db/v1/queries/app.rs`

## Table of Contents

* [async fn list_apps](#list_apps)
* [async fn get_app_by_id](#get_app_by_id)
* [async fn get_apps_by_org](#get_apps_by_org)
* [async fn create_app](#create_app)
* [async fn update_app](#update_app)
* [async fn delete_app](#delete_app)
* [async fn set_maintenance_mode](#set_maintenance_mode)

## Public Items

### async fn list_apps

Retrieves a paginated list of applications from the database.This function fetches a subset of applications based on pagination parameters,ordering them by their ID in ascending order. Pagination helps manage largedatasets by retrieving only a specific "page" of results.# Arguments* `pool` - Database connection pool for executing the query* `page` - Zero-based page number (e.g., 0 for first page, 1 for second page)* `per_page` - Number of records to fetch per page# Returns* `Ok(Vec<App>)` - Successfully retrieved list of applications* `Err(anyhow::Error)` - Failed to fetch applications, with context# Examples```let apps = list_apps(&pool, 0, 10).await?; // Get first 10 apps```

```rust
pub async fn list_apps(pool: &Pool<MySql>, page: i64, per_page: i64) -> anyhow::Result<Vec<App>> {
    println!("Attempting to fetch apps from database...");
```

### async fn get_app_by_id

Retrieves a specific application by its unique identifier.This function fetches a single application record matching the provided ID.It's typically used for retrieving detailed information about a specific application.# Arguments* `pool` - Database connection pool for executing the query* `id` - Unique identifier of the application to retrieve# Returns* `Ok(App)` - Successfully retrieved application* `Err(anyhow::Error)` - Failed to fetch application (including if not found)# Error HandlingReturns an error if no application with the given ID exists or if a databaseerror occurs during the query execution.

```rust
pub async fn get_app_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<App> {
    let app = sqlx::query_as::<_, App>("SELECT * FROM apps WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch app")?;
```

### async fn get_apps_by_org

Retrieves all applications belonging to a specific organization.This function fetches all applications associated with the provided organization ID,ordered by creation date in descending order (newest first). It's typically usedto display all applications owned by an organization.# Arguments* `pool` - Database connection pool for executing the query* `org_id` - Organization identifier to filter applications by# Returns* `Ok(Vec<App>)` - Successfully retrieved list of applications for the organization* `Err(anyhow::Error)` - Failed to fetch applications# NoteThis function will return an empty vector if the organization exists but has no applications.

```rust
pub async fn get_apps_by_org(pool: &Pool<MySql>, org_id: i64) -> anyhow::Result<Vec<App>> {
    let apps =
        sqlx::query_as::<_, App>("SELECT * FROM apps WHERE org_id = ? ORDER BY created_at DESC")
            .bind(org_id)
            .fetch_all(pool)
            .await
```

### async fn create_app

Creates a new application in the database.This function inserts a new application record with the provided parameters.It handles both required fields (name, organization ID) and optional fields.The application is created with maintenance mode disabled by default.# Arguments* `pool` - Database connection pool for executing the query* `name` - Name of the application* `org_id` - Organization ID that the application belongs to* `git_repo` - Optional URL of the Git repository for the application* `git_branch` - Optional branch name in the Git repository* `container_image_url` - Optional URL for a container image* `region_id` - Optional ID of the deployment region# Returns* `Ok(App)` - Successfully created application, including database-assigned fields* `Err(anyhow::Error)` - Failed to create application# Transaction HandlingThis function uses a database transaction to ensure atomicity of the operation.If any part of the operation fails, the entire operation is rolled back.

```rust
pub async fn create_app(
    pool: &Pool<MySql>,
    name: &str,
    org_id: i64,
    git_repo: Option<&str>,
    git_branch: Option<&str>,
```

### async fn update_app

Updates an existing application in the database.This function modifies an application record with the provided parameters.It uses a dynamic SQL query that only updates fields for which values are provided,leaving other fields unchanged. The updated_at timestamp is always updatedto reflect the modification time.# Arguments* `pool` - Database connection pool for executing the query* `id` - Unique identifier of the application to update* `name` - Optional new name for the application* `git_repo` - Optional new Git repository URL* `git_branch` - Optional new Git branch* `container_image_url` - Optional new container image URL* `region_id` - Optional new region ID* `maintenance_mode` - Optional new maintenance mode status# Returns* `Ok(App)` - Successfully updated application with all current values* `Err(anyhow::Error)` - Failed to update application# Dynamic Query BuildingThe function dynamically constructs the UPDATE SQL statement based on whichparameters have values. This ensures the query only updates the fields thatneed to change, improving efficiency and reducing the risk of unintended changes.# Transaction HandlingThis function uses a database transaction to ensure atomicity of the operation.If any part of the operation fails, the entire operation is rolled back.

```rust
pub async fn update_app(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    git_repo: Option<&str>,
    git_branch: Option<&str>,
```

### async fn delete_app

Deletes an application from the database.This function permanently removes an application record with the specified ID.The operation is performed within a transaction to ensure data consistency.# Arguments* `pool` - Database connection pool for executing the query* `id` - Unique identifier of the application to delete# Returns* `Ok(())` - Successfully deleted the application* `Err(anyhow::Error)` - Failed to delete the application# WarningThis operation is irreversible. Once an application is deleted, all associateddata that depends on the application's existence may become invalid.# NoteThis function does not verify if the application exists before attempting deletion.If the application does not exist, the operation will still succeed (as far as SQL is concerned),but no rows will be affected.

```rust
pub async fn delete_app(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### async fn set_maintenance_mode

Sets the maintenance mode status for an application.This function updates only the maintenance_mode field of an application,making it a more efficient alternative to update_app when only this field needs to change. When an application is in maintenance mode, it typicallydisplays a maintenance page to users instead of normal operation.# Arguments* `pool` - Database connection pool for executing the query* `id` - Unique identifier of the application to update* `maintenance_mode` - Whether maintenance mode should be enabled (true) or disabled (false)# Returns* `Ok(App)` - Successfully updated application with the new maintenance mode status* `Err(anyhow::Error)` - Failed to update maintenance mode# Transaction HandlingThis function uses a database transaction to ensure atomicity of the operation.If any part of the operation fails, the entire operation is rolled back.

```rust
pub async fn set_maintenance_mode(
    pool: &Pool<MySql>,
    id: i64,
    maintenance_mode: bool,
) -> anyhow::Result<App> {
    // ... implementation
}
```

## All Public Items

### async fn list_apps

```rust
pub async fn list_apps(pool: &Pool<MySql>, page: i64, per_page: i64) -> anyhow::Result<Vec<App>> {
    println!("Attempting to fetch apps from database...");
```

### async fn get_app_by_id

```rust
pub async fn get_app_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<App> {
    let app = sqlx::query_as::<_, App>("SELECT * FROM apps WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch app")?;
```

### async fn get_apps_by_org

```rust
pub async fn get_apps_by_org(pool: &Pool<MySql>, org_id: i64) -> anyhow::Result<Vec<App>> {
    let apps =
        sqlx::query_as::<_, App>("SELECT * FROM apps WHERE org_id = ? ORDER BY created_at DESC")
            .bind(org_id)
            .fetch_all(pool)
            .await
```

### async fn create_app

```rust
pub async fn create_app(
    pool: &Pool<MySql>,
    name: &str,
    org_id: i64,
    git_repo: Option<&str>,
    git_branch: Option<&str>,
```

### async fn update_app

```rust
pub async fn update_app(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    git_repo: Option<&str>,
    git_branch: Option<&str>,
```

### async fn delete_app

```rust
pub async fn delete_app(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### async fn set_maintenance_mode

```rust
pub async fn set_maintenance_mode(
    pool: &Pool<MySql>,
    id: i64,
    maintenance_mode: bool,
) -> anyhow::Result<App> {
    // ... implementation
}
```

