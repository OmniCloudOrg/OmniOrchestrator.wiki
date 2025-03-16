# region (src/db/v1/queries)

Path: `src/db/v1/queries/region.rs`

## Table of Contents

* [async fn list_regions](#async-fn-list_regions)
* [async fn get_region_by_id](#async-fn-get_region_by_id)
* [async fn create_region](#async-fn-create_region)
* [async fn update_region_status](#async-fn-update_region_status)
* [async fn delete_region](#async-fn-delete_region)
* [async fn get_active_regions](#async-fn-get_active_regions)

# Public Items

## async fn list_regions

```rust
pub async fn list_regions(
    pool: &Pool<MySql>,
    limit: Option<i64>,
    offset: Option<i64>,
) -> anyhow::Result<Vec<Region>> {
```

When both `limit` and `offset` are provided, standard SQL pagination is applied.
If only `limit` is provided, just the first N records are returned.
If neither is provided, all regions are returned (with a safety limit of 100).

## async fn get_region_by_id

```rust
pub async fn get_region_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Region> {
```

Returns an error if no region with the given ID exists or if a database
error occurs during the query execution.

## async fn create_region

```rust
pub async fn create_region(
    pool: &Pool<MySql>,
    name: &str,
    provider: &str,
    status: &str,
) -> anyhow::Result<Region> {
```

Typical region status values include:
- "provisioning" - Region is being set up and not yet ready for deployments
- "active" - Region is fully operational and can accept deployments
- "maintenance" - Region is temporarily unavailable for new deployments
- "deprecated" - Region is being phased out, no new deployments accepted
- "unavailable" - Region is not currently operational

## async fn update_region_status

```rust
pub async fn update_region_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
) -> anyhow::Result<Region> {
```

Changing a region's status may have significant operational impacts:
- Setting to "maintenance" or "unavailable" prevents new deployments
- Status changes should be coordinated with deployment schedules
- Monitoring systems may need to be updated based on region status
- Load balancers may need reconfiguration after status changes

## async fn delete_region

```rust
pub async fn delete_region(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn get_active_regions

```rust
pub async fn get_active_regions(pool: &Pool<MySql>) -> anyhow::Result<Vec<Region>> {
```

Results are filtered by status="active" and ordered by creation time,
with the most recently created regions appearing first in the list.

