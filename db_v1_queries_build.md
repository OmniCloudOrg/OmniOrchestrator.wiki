# build (src/db/v1/queries)

Path: `src/db/v1/queries/build.rs`

## Table of Contents

* [async fn list_builds_paginated](#list_builds_paginated)
* [async fn list_builds_for_app_paginated](#list_builds_for_app_paginated)
* [async fn get_build_by_id](#get_build_by_id)
* [async fn create_build](#create_build)
* [async fn update_build](#update_build)
* [async fn delete_build](#delete_build)
* [async fn delete_builds_for_app](#delete_builds_for_app)

## Public Items

### async fn list_builds_paginated

Retrieves a paginated list of all builds in the system.This function fetches builds with pagination support, ordering them by IDin ascending order (oldest first). It provides a way to browse throughpotentially large numbers of build records without loading them all at once.# Arguments* `pool` - Database connection pool for executing the query* `per_page` - Number of builds to return per page* `page` - Zero-based page number (e.g., 0 for first page, 1 for second page)# Returns* `Ok(Vec<Build>)` - Successfully retrieved list of builds for the requested page* `Err(anyhow::Error)` - Failed to fetch builds# PaginationThe function calculates the appropriate OFFSET as `page * per_page`.For example, with per_page = 10:- page 0 → entries 0-9- page 1 → entries 10-19- page 2 → entries 20-29

```rust
pub async fn list_builds_paginated(
    pool: &Pool<MySql>,
    per_page: i64,
    page: i64,
) -> anyhow::Result<Vec<Build>> {
    // ... implementation
}
```

### async fn list_builds_for_app_paginated

Retrieves a paginated list of builds for a specific application.This function fetches builds associated with a particular application,with pagination support. Results are ordered by build ID in ascending order(oldest first). This is useful for viewing the build history of a specific app.# Arguments* `pool` - Database connection pool for executing the query* `app_id` - Unique identifier of the application whose builds to retrieve* `per_page` - Number of builds to return per page* `offset` - Number of builds to skip (for pagination)# Returns* `Ok(Vec<Build>)` - Successfully retrieved list of builds for the application* `Err(anyhow::Error)` - Failed to fetch builds# NoteUnlike `list_builds_paginated`, this function uses a direct offset valuerather than calculating it from a page number. The caller must calculatethe appropriate offset based on their pagination scheme (typically `page * per_page`).

```rust
pub async fn list_builds_for_app_paginated(
    pool: &Pool<MySql>,
    app_id: i64,
    per_page: i64,
    offset: i64,
) -> anyhow::Result<Vec<Build>> {
    // ... implementation
}
```

### async fn get_build_by_id

Retrieves a specific build by its unique identifier.This function fetches detailed information about a single build record.It's typically used when specific build details are needed, such asviewing build logs or checking build status.# Arguments* `pool` - Database connection pool for executing the query* `id` - Unique identifier of the build to retrieve# Returns* `Ok(Build)` - Successfully retrieved build information* `Err(anyhow::Error)` - Failed to fetch build (including if not found)# Error HandlingReturns an error if no build with the given ID exists or if a databaseerror occurs during the query execution.

```rust
pub async fn get_build_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Build> {
    let build = sqlx::query_as::<_, Build>("SELECT * FROM builds WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch build")?;
```

### async fn create_build

Creates a new build record in the database.This function inserts a new build entry with the provided parameters.It's typically called when a new build process is initiated for an application.# Arguments* `pool` - Database connection pool for executing the query* `app_id` - Identifier of the application this build belongs to* `git_commit` - Git commit hash or identifier for this build* `git_branch` - Git branch name used for this build* `git_repo` - Git repository URL or identifier* `status` - Initial status of the build (e.g., "pending", "in_progress")* `build_log` - Initial build log content (may be empty or contain setup information)# Returns* `Ok(Vec<Build>)` - Successfully created build record(s)* `Err(anyhow::Error)` - Failed to create build record# NoteThe function returns a vector of builds, which is unusual for a creation operationthat typically returns a single record. This may be due to specific implementationrequirements or to accommodate batch creation scenarios.# ImportantThis function doesn't take a transaction parameter, so it commits changesimmediately. For operations that need to be part of a larger transaction,consider enhancing this function to accept a transaction parameter.

```rust
pub async fn create_build(
    pool: &Pool<MySql>,
    app_id: i64,
    git_commit: &str,
    git_branch: &str,
    git_repo: &str,
```

### async fn update_build

Updates an existing build record with new status and log information.This function modifies a build record to reflect the current state of thebuild process. It's typically called during or after a build process toupdate its status and append to the build log.# Arguments* `pool` - Database connection pool for executing the query* `id` - Unique identifier of the build to update* `status` - New status of the build (e.g., "success", "failed", "in_progress")* `build_log` - Updated build log content# Returns* `Ok(Build)` - Successfully updated build record* `Err(anyhow::Error)` - Failed to update build# Use CasesCommon use cases for this function include:- Updating build status as it progresses through different stages- Appending build output to the log as it becomes available- Marking a build as complete with its final status# NoteThis function replaces the entire build log content rather than appending to it.If incremental updates are needed, the caller should fetch the current log,append to it, and then pass the complete updated log to this function.

```rust
pub async fn update_build(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    build_log: &str,
) -> anyhow::Result<Build> {
    // ... implementation
}
```

### async fn delete_build

Deletes a specific build record from the database.This function permanently removes a build record identified by its ID.It's typically used for cleanup operations or when a build was created erroneously.# Arguments* `pool` - Database connection pool for executing the query* `id` - Unique identifier of the build to delete# Returns* `Ok(())` - Successfully deleted the build* `Err(anyhow::Error)` - Failed to delete the build# WarningThis operation is irreversible. Once a build is deleted, all associatedinformation including build logs and status history is permanently lost.# NoteThis function does not verify if the build exists before attempting deletion.If the build does not exist, the operation will still succeed (as far as SQL is concerned),but no rows will be affected.

```rust
pub async fn delete_build(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    sqlx::query("DELETE FROM builds WHERE id = ?")
        .bind(id)
        .execute(pool)
        .await
        .context("Failed to delete build")?;
```

### async fn delete_builds_for_app

Deletes all build records associated with a specific application.This function permanently removes all build records for a given application.It's typically used when an application is being deleted, or when a completebuild history reset is desired.# Arguments* `pool` - Database connection pool for executing the query* `app_id` - Unique identifier of the application whose builds should be deleted# Returns* `Ok(())` - Successfully deleted the builds for the application* `Err(anyhow::Error)` - Failed to delete the builds# WarningThis operation is irreversible and bulk in nature. It will delete all buildrecords for the specified application without any additional confirmation.Use with caution, especially in production environments.# Use CasesCommon scenarios for using this function include:- Application deletion (cleanup of associated data)- Build history purging for storage optimization- Resetting an application's build history before migration or major changes# NoteIf the application has no builds, this operation will succeed but affect zero rows.

```rust
pub async fn delete_builds_for_app(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<()> {
    sqlx::query("DELETE FROM builds WHERE app_id = ?")
        .bind(app_id)
        .execute(pool)
        .await
        .context("Failed to delete builds for app")?;
```

## All Public Items

### async fn list_builds_paginated

```rust
pub async fn list_builds_paginated(
    pool: &Pool<MySql>,
    per_page: i64,
    page: i64,
) -> anyhow::Result<Vec<Build>> {
    // ... implementation
}
```

### async fn list_builds_for_app_paginated

```rust
pub async fn list_builds_for_app_paginated(
    pool: &Pool<MySql>,
    app_id: i64,
    per_page: i64,
    offset: i64,
) -> anyhow::Result<Vec<Build>> {
    // ... implementation
}
```

### async fn get_build_by_id

```rust
pub async fn get_build_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Build> {
    let build = sqlx::query_as::<_, Build>("SELECT * FROM builds WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch build")?;
```

### async fn create_build

```rust
pub async fn create_build(
    pool: &Pool<MySql>,
    app_id: i64,
    git_commit: &str,
    git_branch: &str,
    git_repo: &str,
```

### async fn update_build

```rust
pub async fn update_build(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    build_log: &str,
) -> anyhow::Result<Build> {
    // ... implementation
}
```

### async fn delete_build

```rust
pub async fn delete_build(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    sqlx::query("DELETE FROM builds WHERE id = ?")
        .bind(id)
        .execute(pool)
        .await
        .context("Failed to delete build")?;
```

### async fn delete_builds_for_app

```rust
pub async fn delete_builds_for_app(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<()> {
    sqlx::query("DELETE FROM builds WHERE app_id = ?")
        .bind(app_id)
        .execute(pool)
        .await
        .context("Failed to delete builds for app")?;
```

