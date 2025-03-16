# build (src/db/v1/queries)

Path: `src/db/v1/queries/build.rs`

## Table of Contents

* [async fn list_builds_paginated](#async-fn-list_builds_paginated)
* [async fn list_builds_for_app_paginated](#async-fn-list_builds_for_app_paginated)
* [async fn get_build_by_id](#async-fn-get_build_by_id)
* [async fn create_build](#async-fn-create_build)
* [async fn update_build](#async-fn-update_build)
* [async fn delete_build](#async-fn-delete_build)
* [async fn delete_builds_for_app](#async-fn-delete_builds_for_app)

# Public Items

## async fn list_builds_paginated

```rust
pub async fn list_builds_paginated(
    pool: &Pool<MySql>,
    per_page: i64,
    page: i64,
) -> anyhow::Result<Vec<Build>> {
```

The function calculates the appropriate OFFSET as `page * per_page`.
For example, with per_page = 10:
- page 0 → entries 0-9
- page 1 → entries 10-19
- page 2 → entries 20-29

## async fn list_builds_for_app_paginated

```rust
pub async fn list_builds_for_app_paginated(
    pool: &Pool<MySql>,
    app_id: i64,
    per_page: i64,
    offset: i64,
) -> anyhow::Result<Vec<Build>> {
```

Unlike `list_builds_paginated`, this function uses a direct offset value
rather than calculating it from a page number. The caller must calculate
the appropriate offset based on their pagination scheme (typically `page * per_page`).

## async fn get_build_by_id

```rust
pub async fn get_build_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Build> {
```

Returns an error if no build with the given ID exists or if a database
error occurs during the query execution.

## async fn create_build

```rust
pub async fn create_build(
    pool: &Pool<MySql>,
    app_id: i64,
    git_commit: &str,
    git_branch: &str,
    git_repo: &str,
    status: &str,
    build_log: &str,
) -> anyhow::Result<Vec<Build>> {
```

This function doesn't take a transaction parameter, so it commits changes
immediately. For operations that need to be part of a larger transaction,
consider enhancing this function to accept a transaction parameter.

## async fn update_build

```rust
pub async fn update_build(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    build_log: &str,
) -> anyhow::Result<Build> {
```

This function replaces the entire build log content rather than appending to it.
If incremental updates are needed, the caller should fetch the current log,
append to it, and then pass the complete updated log to this function.

## async fn delete_build

```rust
pub async fn delete_build(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
```

This function does not verify if the build exists before attempting deletion.
If the build does not exist, the operation will still succeed (as far as SQL is concerned),
but no rows will be affected.

## async fn delete_builds_for_app

```rust
pub async fn delete_builds_for_app(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<()> {
```

If the application has no builds, this operation will succeed but affect zero rows.

