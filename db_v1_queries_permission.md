# permission (src/db/v1/queries)

Path: `src/db/v1/queries/permission.rs`

## Table of Contents

* [async fn list_roles](#async-fn-list_roles)
* [async fn get_role_by_id](#async-fn-get_role_by_id)
* [async fn create_role](#async-fn-create_role)
* [async fn update_role](#async-fn-update_role)
* [async fn delete_role](#async-fn-delete_role)
* [async fn list_permissions](#async-fn-list_permissions)
* [async fn get_permission_by_id](#async-fn-get_permission_by_id)
* [async fn create_permission](#async-fn-create_permission)
* [async fn update_permission](#async-fn-update_permission)
* [async fn delete_permission](#async-fn-delete_permission)
* [async fn assign_permission_to_role](#async-fn-assign_permission_to_role)
* [async fn remove_permission_from_role](#async-fn-remove_permission_from_role)
* [async fn get_role_permissions](#async-fn-get_role_permissions)
* [async fn assign_role_to_user](#async-fn-assign_role_to_user)
* [async fn remove_role_from_user](#async-fn-remove_role_from_user)
* [async fn get_user_roles](#async-fn-get_user_roles)
* [async fn get_user_permissions](#async-fn-get_user_permissions)

# Public Items

## async fn list_roles

```rust
pub async fn list_roles(pool: &Pool<MySql>) -> anyhow::Result<Vec<Role>> {
```

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting

## async fn get_role_by_id

```rust
pub async fn get_role_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Role> {
```

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.

## async fn create_role

```rust
pub async fn create_role(
    pool: &Pool<MySql>,
    name: &str,
    description: Option<&str>,
) -> anyhow::Result<Role> {
```

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.

## async fn update_role

```rust
pub async fn update_role(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    description: Option<&str>,
) -> anyhow::Result<Role> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn delete_role

```rust
pub async fn delete_role(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn list_permissions

```rust
pub async fn list_permissions(pool: &Pool<MySql>) -> anyhow::Result<Vec<Permission>> {
```

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting

## async fn get_permission_by_id

```rust
pub async fn get_permission_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Permission> {
```

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.

## async fn create_permission

```rust
pub async fn create_permission(
    pool: &Pool<MySql>,
    name: &str,
    description: Option<String>,
    resource_type: String,
) -> anyhow::Result<Permission> {
```

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.

## async fn update_permission

```rust
pub async fn update_permission(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    description: Option<&str>,
    resource_type: Option<&str>,
) -> anyhow::Result<Permission> {
```

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.

## async fn delete_permission

```rust
pub async fn delete_permission(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn assign_permission_to_role

```rust
pub async fn assign_permission_to_role(
    pool: &Pool<MySql>,
    permission_id: i64,
    role_id: i64,
) -> anyhow::Result<()> {
```

After this operation, all users who have the specified role will effectively
gain the assigned permission.

## async fn remove_permission_from_role

```rust
pub async fn remove_permission_from_role(
    pool: &Pool<MySql>,
    permission_id: i64,
    role_id: i64,
) -> anyhow::Result<()> {
```

After this operation, users who have the specified role will no longer have the
capability granted by this permission, unless they have another role that includes it.

## async fn get_role_permissions

```rust
pub async fn get_role_permissions(
    pool: &Pool<MySql>,
    role_id: i64,
) -> anyhow::Result<Vec<Permission>> {
```

This function performs a JOIN operation between the permissions and permissions_role
tables to find all permissions associated with the specified role.

## async fn assign_role_to_user

```rust
pub async fn assign_role_to_user(
    pool: &Pool<MySql>,
    user_id: i64,
    role_id: i64,
) -> anyhow::Result<()> {
```

After this operation, the user will have all permissions associated with
the assigned role, as determined by the permissions_role table.

## async fn remove_role_from_user

```rust
pub async fn remove_role_from_user(
    pool: &Pool<MySql>,
    user_id: i64,
    role_id: i64,
) -> anyhow::Result<()> {
```

After this operation, the user will no longer have the permissions granted
by this role, unless they have other roles that include the same permissions.

## async fn get_user_roles

```rust
pub async fn get_user_roles(pool: &Pool<MySql>, user_id: i64) -> anyhow::Result<Vec<Role>> {
```

This function performs a JOIN operation between the roles and role_user
tables to find all roles associated with the specified user.

## async fn get_user_permissions

```rust
pub async fn get_user_permissions(
    pool: &Pool<MySql>,
    user_id: i64,
) -> anyhow::Result<Vec<Permission>> {
```

This query can be relatively expensive in systems with many roles and permissions.
Consider caching the results when appropriate, especially for frequently accessed users.

