# deployment (src/db/v1/queries)

Path: `src/db/v1/queries/deployment.rs`

## Table of Contents

* [async fn list_builds](#async-fn-list_builds)
* [async fn get_build_by_id](#async-fn-get_build_by_id)
* [async fn create_build](#async-fn-create_build)
* [async fn update_build_status](#async-fn-update_build_status)
* [async fn get_latest_successful_build](#async-fn-get_latest_successful_build)
* [async fn delete_build](#async-fn-delete_build)
* [async fn get_app_builds](#async-fn-get_app_builds)
* [async fn list_deployments](#async-fn-list_deployments)
* [async fn get_deployment_by_id](#async-fn-get_deployment_by_id)
* [async fn create_deployment](#async-fn-create_deployment)
* [async fn update_deployment_status](#async-fn-update_deployment_status)
* [async fn get_latest_deployment](#async-fn-get_latest_deployment)
* [async fn get_successful_deployments](#async-fn-get_successful_deployments)
* [async fn delete_deployment](#async-fn-delete_deployment)
* [async fn get_app_deployments](#async-fn-get_app_deployments)
* [async fn get_deployment_with_build](#async-fn-get_deployment_with_build)

# Public Items

## async fn list_builds

```rust
pub async fn list_builds(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Build>> {
```

This function returns all builds without pagination. For applications with
a large number of builds, consider using `get_app_builds` which supports
pagination.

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
    source_version: Option<&str>,
) -> anyhow::Result<Build> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn update_build_status

```rust
pub async fn update_build_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    started_at: Option<DateTime<Utc>>,
    completed_at: Option<DateTime<Utc>>,
) -> anyhow::Result<Build> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn get_latest_successful_build

```rust
pub async fn get_latest_successful_build(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Build> {
```

Common use cases include:
- Determining what to deploy when a user requests "deploy latest build"
- Showing the latest valid build in the application dashboard
- Computing time since last successful build for metrics

## async fn delete_build

```rust
pub async fn delete_build(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn get_app_builds

```rust
pub async fn get_app_builds(
    pool: &Pool<MySql>,
    app_id: i64,
    limit: i64,
    offset: i64,
) -> anyhow::Result<Vec<Build>> {
```

This function is preferred over `list_builds` when dealing with applications
that have a large number of builds, as it allows for efficient pagination.

## async fn list_deployments

```rust
pub async fn list_deployments(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Deployment>> {
```

This function returns all deployments without pagination. For applications with
a large number of deployments, consider using `get_app_deployments` which
supports pagination.

## async fn get_deployment_by_id

```rust
pub async fn get_deployment_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Deployment> {
```

Returns an error if no deployment with the given ID exists or if a database
error occurs during the query execution.

## async fn create_deployment

```rust
pub async fn create_deployment(
    pool: &Pool<MySql>,
    app_id: i64,
    build_id: i64,
) -> anyhow::Result<Deployment> {
```

This allows tracking which version of the application is deployed and when.

## async fn update_deployment_status

```rust
pub async fn update_deployment_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    started_at: Option<DateTime<Utc>>,
    completed_at: Option<DateTime<Utc>>,
) -> anyhow::Result<Deployment> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn get_latest_deployment

```rust
pub async fn get_latest_deployment(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Deployment> {
```

Common use cases include:
- Showing the current deployment status in application dashboards
- Determining if a deployment is in progress
- Computing time since last deployment for metrics

## async fn get_successful_deployments

```rust
pub async fn get_successful_deployments(
    pool: &Pool<MySql>,
    app_id: i64,
    limit: i64,
) -> anyhow::Result<Vec<Deployment>> {
```

Common use cases include:
- Providing a list of deployments that can be rolled back to
- Showing deployment history in application dashboards
- Tracking successful deployment frequency for metrics

## async fn delete_deployment

```rust
pub async fn delete_deployment(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn get_app_deployments

```rust
pub async fn get_app_deployments(
    pool: &Pool<MySql>,
    app_id: i64,
    limit: i64,
    offset: i64,
) -> anyhow::Result<Vec<Deployment>> {
```

This function is preferred over `list_deployments` when dealing with applications
that have a large number of deployments, as it allows for efficient pagination.

## async fn get_deployment_with_build

```rust
pub async fn get_deployment_with_build(
    pool: &Pool<MySql>,
    deployment_id: i64,
) -> anyhow::Result<(Deployment, Build)> {
```

This function performs a JOIN operation to fetch both deployment and build data
in a single query, which is more efficient than making two separate database calls.

