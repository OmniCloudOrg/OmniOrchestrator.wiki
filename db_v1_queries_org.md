# org (src/db/v1/queries)

Path: `src/db/v1/queries/org.rs`

## Table of Contents

* [async fn list_orgs](#list_orgs)
* [async fn get_org_by_id](#get_org_by_id)
* [async fn create_org](#create_org)
* [async fn update_org](#update_org)
* [async fn delete_org](#delete_org)
* [async fn add_org_member](#add_org_member)
* [async fn remove_org_member](#remove_org_member)
* [async fn update_org_member_role](#update_org_member_role)

## Public Items

### async fn list_orgs

Retrieves all organizations in the system, ordered by creation time.This function fetches all organization records from the database, withthe most recently created organizations first. It provides a complete viewof all organizations in the system.# Arguments* `pool` - Database connection pool for executing the query# Returns* `Ok(Vec<Org>)` - Successfully retrieved list of organizations* `Err(anyhow::Error)` - Failed to fetch organizations# Use CasesCommon use cases include:- Administrative dashboards showing all organizations- System-wide reports and analytics- Multi-tenant application management

```rust
pub async fn list_orgs(pool: &Pool<MySql>) -> anyhow::Result<Vec<Org>> {
    let orgs = sqlx::query_as::<_, Org>("SELECT * FROM orgs ORDER BY created_at DESC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch organizations")?;
```

### async fn get_org_by_id

Retrieves a specific organization by its unique identifier.This function fetches detailed information about a single organization record.It's typically used when specific organization details are needed, such asfor displaying organization profiles or handling organization-specific operations.# Arguments* `pool` - Database connection pool for executing the query* `id` - Unique identifier of the organization to retrieve# Returns* `Ok(Org)` - Successfully retrieved organization information* `Err(anyhow::Error)` - Failed to fetch organization (including if not found)# Error HandlingReturns an error if no organization with the given ID exists or if a databaseerror occurs during the query execution.

```rust
pub async fn get_org_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Org> {
    let org = sqlx::query_as::<_, Org>("SELECT * FROM orgs WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch organization")?;
```

### async fn create_org

Creates a new organization in the system.This function inserts a new organization record with the provided name.It uses a transaction to ensure data consistency during the creation process.# Arguments* `pool` - Database connection pool for executing the query* `name` - Name of the new organization# Returns* `Ok(Org)` - Successfully created organization record* `Err(anyhow::Error)` - Failed to create organization record# Transaction HandlingThis function uses a database transaction to ensure atomicity of the operation.If any part of the operation fails, the entire operation is rolled back.# NoteThe created organization will have system-generated values for:- `id` - Auto-incremented primary key- `created_at` - Timestamp of creation- `updated_at` - Initially same as creation timestamp

```rust
pub async fn create_org(pool: &Pool<MySql>, name: &str) -> anyhow::Result<Org> {
    let mut tx = pool.begin().await?;
```

### async fn update_org

Updates an existing organization's information.This function modifies an organization record with the provided name.It also updates the `updated_at` timestamp to reflect the modification time.# Arguments* `pool` - Database connection pool for executing the query* `id` - Unique identifier of the organization to update* `name` - New name for the organization# Returns* `Ok(Org)` - Successfully updated organization record* `Err(anyhow::Error)` - Failed to update organization# Transaction HandlingThis function uses a database transaction to ensure atomicity of the operation.If any part of the operation fails, the entire operation is rolled back.# Error HandlingReturns an error if no organization with the given ID exists or if a databaseerror occurs during the update operation.

```rust
pub async fn update_org(pool: &Pool<MySql>, id: i64, name: &str) -> anyhow::Result<Org> {
    let mut tx = pool.begin().await?;
```

### async fn delete_org

Deletes an organization from the system.This function permanently removes an organization record from the database.It should be used with caution, as it typically has significant implicationsfor associated data and user access.# Arguments* `pool` - Database connection pool for executing the query* `id` - Unique identifier of the organization to delete# Returns* `Ok(())` - Successfully deleted the organization* `Err(anyhow::Error)` - Failed to delete the organization# WarningThis operation is irreversible. Consider the implications before deletingorganizations, especially those with active users or resources.# ImportantThis function only deletes the organization record itself. It does not cascadedelete related records such as organization members, applications, or otherresources associated with the organization. Consider implementing cascadingdelete logic or foreign key constraints if needed.# Transaction HandlingThis function uses a database transaction to ensure atomicity of the operation.If any part of the operation fails, the entire operation is rolled back.

```rust
pub async fn delete_org(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### async fn add_org_member

Adds a user as a member of an organization with a specific role.This function creates a relationship between a user and an organization,assigning the user a role within that organization. This role typicallydetermines the user's permissions and access level within the organization.# Arguments* `pool` - Database connection pool for executing the query* `org_id` - Unique identifier of the organization* `user_id` - Unique identifier of the user to add* `role` - Role to assign to the user within the organization (e.g., "admin", "member")# Returns* `Ok(())` - Successfully added the user to the organization* `Err(anyhow::Error)` - Failed to add the user to the organization# UniquenessThis function assumes that the combination of `org_id` and `user_id`must be unique in the orgmember table. If a user is already a memberof the organization, the operation will fail with a unique constraint violation.# Transaction HandlingThis function uses a database transaction to ensure atomicity of the operation.If any part of the operation fails, the entire operation is rolled back.

```rust
pub async fn add_org_member(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
    role: &str,
) -> anyhow::Result<()> {
    // ... implementation
}
```

### async fn remove_org_member

Removes a user from an organization.This function deletes the relationship between a user and an organization,effectively revoking the user's membership and access to the organization's resources.# Arguments* `pool` - Database connection pool for executing the query* `org_id` - Unique identifier of the organization* `user_id` - Unique identifier of the user to remove# Returns* `Ok(())` - Successfully removed the user from the organization* `Err(anyhow::Error)` - Failed to remove the user from the organization# ImportantThis function only removes the membership relationship. It does not perform anycleanup of resources owned by or associated with the user within the organization.Additional logic may be needed to handle resource ownership transfer or deletion.# Transaction HandlingThis function uses a database transaction to ensure atomicity of the operation.If any part of the operation fails, the entire operation is rolled back.

```rust
pub async fn remove_org_member(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
) -> anyhow::Result<()> {
    // ... implementation
}
```

### async fn update_org_member_role

Updates a user's role within an organization.This function modifies the role assigned to a user within an organization,which typically affects their permissions and access level. This is usefulfor promoting or demoting users within the organization's hierarchy.# Arguments* `pool` - Database connection pool for executing the query* `org_id` - Unique identifier of the organization* `user_id` - Unique identifier of the user whose role to update* `role` - New role to assign to the user (e.g., "admin", "member")# Returns* `Ok(())` - Successfully updated the user's role* `Err(anyhow::Error)` - Failed to update the user's role# Error HandlingReturns an error if the user is not a member of the organization or if a databaseerror occurs during the update operation.# Transaction HandlingThis function uses a database transaction to ensure atomicity of the operation.If any part of the operation fails, the entire operation is rolled back.# Authorization ConsiderationsThis function only performs the database operation to update a role. It does notimplement any authorization logic to determine if the requesting user has permissionto change roles. Such checks should be implemented in the business logic layer.

```rust
pub async fn update_org_member_role(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
    role: &str,
) -> anyhow::Result<()> {
    // ... implementation
}
```

## All Public Items

### async fn list_orgs

```rust
pub async fn list_orgs(pool: &Pool<MySql>) -> anyhow::Result<Vec<Org>> {
    let orgs = sqlx::query_as::<_, Org>("SELECT * FROM orgs ORDER BY created_at DESC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch organizations")?;
```

### async fn get_org_by_id

```rust
pub async fn get_org_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Org> {
    let org = sqlx::query_as::<_, Org>("SELECT * FROM orgs WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch organization")?;
```

### async fn create_org

```rust
pub async fn create_org(pool: &Pool<MySql>, name: &str) -> anyhow::Result<Org> {
    let mut tx = pool.begin().await?;
```

### async fn update_org

```rust
pub async fn update_org(pool: &Pool<MySql>, id: i64, name: &str) -> anyhow::Result<Org> {
    let mut tx = pool.begin().await?;
```

### async fn delete_org

```rust
pub async fn delete_org(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### async fn add_org_member

```rust
pub async fn add_org_member(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
    role: &str,
) -> anyhow::Result<()> {
    // ... implementation
}
```

### async fn remove_org_member

```rust
pub async fn remove_org_member(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
) -> anyhow::Result<()> {
    // ... implementation
}
```

### async fn update_org_member_role

```rust
pub async fn update_org_member_role(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
    role: &str,
) -> anyhow::Result<()> {
    // ... implementation
}
```

