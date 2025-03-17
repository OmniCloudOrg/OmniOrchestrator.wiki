# region (src/db/v1/queries)

Path: `src/db/v1/queries/region.rs`

## Table of Contents

* [async fn list_regions](#list_regions)
* [async fn get_region_by_id](#get_region_by_id)
* [async fn create_region](#create_region)
* [async fn update_region_status](#update_region_status)
* [async fn delete_region](#delete_region)
* [async fn get_active_regions](#get_active_regions)

## Public Items

### async fn list_regions

Retrieves a paginated list of deployment regions.This function fetches regions from the database with optional pagination support.Results are ordered by creation time with the most recently created regions first.# Arguments* `pool` - Database connection pool for executing the query* `limit` - Optional maximum number of regions to return (defaults to 100 if not specified)* `offset` - Optional number of regions to skip (for pagination)# Returns* `Ok(Vec<Region>)` - Successfully retrieved list of regions* `Err(anyhow::Error)` - Failed to fetch regions# Dynamic Query BuildingThis function uses SQLx's QueryBuilder to dynamically construct a SQL querybased on whether pagination parameters are provided. This approach is moreefficient than building strings manually and protects against SQL injection.# PaginationWhen both `limit` and `offset` are provided, standard SQL pagination is applied.If only `limit` is provided, just the first N records are returned.If neither is provided, all regions are returned (with a safety limit of 100).

```rust
pub async fn list_regions(
    pool: &Pool<MySql>,
    limit: Option<i64>,
    offset: Option<i64>,
) -> anyhow::Result<Vec<Region>> {
    // ... implementation
}
```

### async fn get_region_by_id

Retrieves a specific region by its unique identifier.This function fetches detailed information about a single region record.It's typically used when specific region details are needed, such asfor displaying region information or resource allocation.# Arguments* `pool` - Database connection pool for executing the query* `id` - Unique identifier of the region to retrieve# Returns* `Ok(Region)` - Successfully retrieved region information* `Err(anyhow::Error)` - Failed to fetch region (including if not found)# Error HandlingReturns an error if no region with the given ID exists or if a databaseerror occurs during the query execution.

```rust
pub async fn get_region_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Region> {
    let region = sqlx::query_as::<_, Region>("SELECT * FROM regions WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch region")?;
```

### async fn create_region

Creates a new deployment region in the system.This function registers a new region for application deployments.Regions typically represent geographical deployment locations ordistinct cloud provider environments.# Arguments* `pool` - Database connection pool for executing the query* `name` - Name of the region (typically a geographical identifier like "us-east", "eu-west")* `provider` - Cloud or infrastructure provider (e.g., "aws", "gcp", "azure", "on-prem")* `status` - Initial status of the region (e.g., "provisioning", "active", "maintenance")# Returns* `Ok(Region)` - Successfully created region record* `Err(anyhow::Error)` - Failed to create region record# Transaction HandlingThis function uses a database transaction to ensure atomicity of the operation.If any part of the operation fails, the entire operation is rolled back.# Common Region StatesTypical region status values include:- "provisioning" - Region is being set up and not yet ready for deployments- "active" - Region is fully operational and can accept deployments- "maintenance" - Region is temporarily unavailable for new deployments- "deprecated" - Region is being phased out, no new deployments accepted- "unavailable" - Region is not currently operational

```rust
pub async fn create_region(
    pool: &Pool<MySql>,
    name: &str,
    provider: &str,
    status: &str,
) -> anyhow::Result<Region> {
    // ... implementation
}
```

### async fn update_region_status

Updates the status of an existing deployment region.This function changes the operational status of a region, which affectswhether new deployments can be directed to it. Status changes are criticaloperations that can affect application availability and deployment strategies.# Arguments* `pool` - Database connection pool for executing the query* `id` - Unique identifier of the region to update* `status` - New status for the region (e.g., "active", "maintenance", "unavailable")# Returns* `Ok(Region)` - Successfully updated region record* `Err(anyhow::Error)` - Failed to update region# Transaction HandlingThis function uses a database transaction to ensure atomicity of the operation.If any part of the operation fails, the entire operation is rolled back.# Operational ImpactChanging a region's status may have significant operational impacts:- Setting to "maintenance" or "unavailable" prevents new deployments- Status changes should be coordinated with deployment schedules- Monitoring systems may need to be updated based on region status- Load balancers may need reconfiguration after status changes

```rust
pub async fn update_region_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
) -> anyhow::Result<Region> {
    // ... implementation
}
```

### async fn delete_region

Deletes a deployment region from the system.This function permanently removes a region record from the database.It should be used with extreme caution, as it may affect deployed applicationsand infrastructure allocation.# Arguments* `pool` - Database connection pool for executing the query* `id` - Unique identifier of the region to delete# Returns* `Ok(())` - Successfully deleted the region* `Err(anyhow::Error)` - Failed to delete the region# WarningThis operation is irreversible and potentially dangerous. Instead of deletingregions, consider changing their status to "deprecated" or "unavailable" first,and ensure no active deployments exist in the region before deletion.# Cascading EffectsDepending on the database schema and application logic:- Deployed applications in this region may lose their region reference- Foreign key constraints may prevent deletion if the region is in use- Monitoring, billing, and operational systems may be affected# Transaction HandlingThis function uses a database transaction to ensure atomicity of the operation.If any part of the operation fails, the entire operation is rolled back.

```rust
pub async fn delete_region(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### async fn get_active_regions

Retrieves all active deployment regions.This function fetches all regions with a status of "active", indicatingthey are available for new deployments. It's typically used for deploymenttarget selection and region availability displays.# Arguments* `pool` - Database connection pool for executing the query# Returns* `Ok(Vec<Region>)` - Successfully retrieved list of active regions* `Err(anyhow::Error)` - Failed to fetch active regions# Use CasesCommon use cases include:- Populating region selection dropdowns in deployment interfaces- Determining valid deployment targets for automated processes- Calculating resource availability across active regions- Health status dashboards showing operational deployment locations# Query DetailsResults are filtered by status="active" and ordered by creation time,with the most recently created regions appearing first in the list.

```rust
pub async fn get_active_regions(pool: &Pool<MySql>) -> anyhow::Result<Vec<Region>> {
    let regions = sqlx::query_as::<_, Region>(
        "SELECT * FROM regions WHERE status = 'active' ORDER BY created_at DESC",
    )
    .fetch_all(pool)
    .await
```

## All Public Items

### async fn list_regions

```rust
pub async fn list_regions(
    pool: &Pool<MySql>,
    limit: Option<i64>,
    offset: Option<i64>,
) -> anyhow::Result<Vec<Region>> {
    // ... implementation
}
```

### async fn get_region_by_id

```rust
pub async fn get_region_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Region> {
    let region = sqlx::query_as::<_, Region>("SELECT * FROM regions WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch region")?;
```

### async fn create_region

```rust
pub async fn create_region(
    pool: &Pool<MySql>,
    name: &str,
    provider: &str,
    status: &str,
) -> anyhow::Result<Region> {
    // ... implementation
}
```

### async fn update_region_status

```rust
pub async fn update_region_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
) -> anyhow::Result<Region> {
    // ... implementation
}
```

### async fn delete_region

```rust
pub async fn delete_region(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### async fn get_active_regions

```rust
pub async fn get_active_regions(pool: &Pool<MySql>) -> anyhow::Result<Vec<Region>> {
    let regions = sqlx::query_as::<_, Region>(
        "SELECT * FROM regions WHERE status = 'active' ORDER BY created_at DESC",
    )
    .fetch_all(pool)
    .await
```

