# org (src/db/v1/queries)

Path: `src/db/v1/queries/org.rs`

## Table of Contents

* [async fn list_orgs](#async-fn-list_orgs)
* [async fn get_org_by_id](#async-fn-get_org_by_id)
* [async fn create_org](#async-fn-create_org)
* [async fn update_org](#async-fn-update_org)
* [async fn delete_org](#async-fn-delete_org)
* [async fn add_org_member](#async-fn-add_org_member)
* [async fn remove_org_member](#async-fn-remove_org_member)
* [async fn update_org_member_role](#async-fn-update_org_member_role)

# Public Items

## async fn list_orgs

```rust
pub async fn list_orgs(pool: &Pool<MySql>) -> anyhow::Result<Vec<Org>> {
```

Common use cases include:
- Administrative dashboards showing all organizations
- System-wide reports and analytics
- Multi-tenant application management

## async fn get_org_by_id

```rust
pub async fn get_org_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Org> {
```

Returns an error if no organization with the given ID exists or if a database
error occurs during the query execution.

## async fn create_org

```rust
pub async fn create_org(pool: &Pool<MySql>, name: &str) -> anyhow::Result<Org> {
```

The created organization will have system-generated values for:
- `id` - Auto-incremented primary key
- `created_at` - Timestamp of creation
- `updated_at` - Initially same as creation timestamp

## async fn update_org

```rust
pub async fn update_org(pool: &Pool<MySql>, id: i64, name: &str) -> anyhow::Result<Org> {
```

Returns an error if no organization with the given ID exists or if a database
error occurs during the update operation.

## async fn delete_org

```rust
pub async fn delete_org(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn add_org_member

```rust
pub async fn add_org_member(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
    role: &str,
) -> anyhow::Result<()> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn remove_org_member

```rust
pub async fn remove_org_member(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
) -> anyhow::Result<()> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn update_org_member_role

```rust
pub async fn update_org_member_role(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
    role: &str,
) -> anyhow::Result<()> {
```

This function only performs the database operation to update a role. It does not
implement any authorization logic to determine if the requesting user has permission
to change roles. Such checks should be implemented in the business logic layer.

