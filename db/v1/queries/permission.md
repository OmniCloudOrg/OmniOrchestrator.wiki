# permission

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

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting

## async fn get_role_by_id

```rust
pub async fn get_role_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Role> {
```

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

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

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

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

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn delete_role

```rust
pub async fn delete_role(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
```

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn list_permissions

```rust
pub async fn list_permissions(pool: &Pool<MySql>) -> anyhow::Result<Vec<Permission>> {
```

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting

## async fn get_permission_by_id

```rust
pub async fn get_permission_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Permission> {
```

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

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

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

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

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.

## async fn delete_permission

```rust
pub async fn delete_permission(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
```

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.
Deletes a permission from the system.

This function permanently removes a permission record from the database.
It should be used with caution, as it affects role capabilities and
may impact system access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to delete

# Returns

* `Ok(())` - Successfully deleted the permission
* `Err(anyhow::Error)` - Failed to delete the permission

# Warning

This operation is irreversible. Before deleting a permission, consider:
- Roles with this permission will lose the associated capability
- Relationships in permissions_role table may need to be cleaned up
- System functionality may be affected if critical permissions are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the permission is in use
- Leave orphaned records if cascading deletes are not configured
- Affect user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.
Deletes a permission from the system.

This function permanently removes a permission record from the database.
It should be used with caution, as it affects role capabilities and
may impact system access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to delete

# Returns

* `Ok(())` - Successfully deleted the permission
* `Err(anyhow::Error)` - Failed to delete the permission

# Warning

This operation is irreversible. Before deleting a permission, consider:
- Roles with this permission will lose the associated capability
- Relationships in permissions_role table may need to be cleaned up
- System functionality may be affected if critical permissions are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the permission is in use
- Leave orphaned records if cascading deletes are not configured
- Affect user access to system features

# Transaction Handling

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

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.
Deletes a permission from the system.

This function permanently removes a permission record from the database.
It should be used with caution, as it affects role capabilities and
may impact system access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to delete

# Returns

* `Ok(())` - Successfully deleted the permission
* `Err(anyhow::Error)` - Failed to delete the permission

# Warning

This operation is irreversible. Before deleting a permission, consider:
- Roles with this permission will lose the associated capability
- Relationships in permissions_role table may need to be cleaned up
- System functionality may be affected if critical permissions are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the permission is in use
- Leave orphaned records if cascading deletes are not configured
- Affect user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Assigns a permission to a role.

This function creates an association between a permission and a role,
granting the capability represented by the permission to users who have
the specified role. This is a core operation in the RBAC system for
building role capabilities.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to assign
* `role_id` - Unique identifier of the role to receive the permission

# Returns

* `Ok(())` - Successfully assigned the permission to the role
* `Err(anyhow::Error)` - Failed to assign the permission

# Uniqueness

This function assumes that the combination of `permission_id` and `role_id`
must be unique in the permissions_role table. If this association already
exists, the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, all users who have the specified role will effectively
gain the assigned permission.

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.
Deletes a permission from the system.

This function permanently removes a permission record from the database.
It should be used with caution, as it affects role capabilities and
may impact system access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to delete

# Returns

* `Ok(())` - Successfully deleted the permission
* `Err(anyhow::Error)` - Failed to delete the permission

# Warning

This operation is irreversible. Before deleting a permission, consider:
- Roles with this permission will lose the associated capability
- Relationships in permissions_role table may need to be cleaned up
- System functionality may be affected if critical permissions are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the permission is in use
- Leave orphaned records if cascading deletes are not configured
- Affect user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Assigns a permission to a role.

This function creates an association between a permission and a role,
granting the capability represented by the permission to users who have
the specified role. This is a core operation in the RBAC system for
building role capabilities.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to assign
* `role_id` - Unique identifier of the role to receive the permission

# Returns

* `Ok(())` - Successfully assigned the permission to the role
* `Err(anyhow::Error)` - Failed to assign the permission

# Uniqueness

This function assumes that the combination of `permission_id` and `role_id`
must be unique in the permissions_role table. If this association already
exists, the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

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

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.
Deletes a permission from the system.

This function permanently removes a permission record from the database.
It should be used with caution, as it affects role capabilities and
may impact system access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to delete

# Returns

* `Ok(())` - Successfully deleted the permission
* `Err(anyhow::Error)` - Failed to delete the permission

# Warning

This operation is irreversible. Before deleting a permission, consider:
- Roles with this permission will lose the associated capability
- Relationships in permissions_role table may need to be cleaned up
- System functionality may be affected if critical permissions are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the permission is in use
- Leave orphaned records if cascading deletes are not configured
- Affect user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Assigns a permission to a role.

This function creates an association between a permission and a role,
granting the capability represented by the permission to users who have
the specified role. This is a core operation in the RBAC system for
building role capabilities.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to assign
* `role_id` - Unique identifier of the role to receive the permission

# Returns

* `Ok(())` - Successfully assigned the permission to the role
* `Err(anyhow::Error)` - Failed to assign the permission

# Uniqueness

This function assumes that the combination of `permission_id` and `role_id`
must be unique in the permissions_role table. If this association already
exists, the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, all users who have the specified role will effectively
gain the assigned permission.
Removes a permission from a role.

This function deletes the association between a permission and a role,
revoking the capability represented by the permission from users who have
the specified role. This is used to adjust role capabilities in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to remove
* `role_id` - Unique identifier of the role from which to remove the permission

# Returns

* `Ok(())` - Successfully removed the permission from the role
* `Err(anyhow::Error)` - Failed to remove the permission

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, users who have the specified role will no longer have the
capability granted by this permission, unless they have another role that includes it.

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.
Deletes a permission from the system.

This function permanently removes a permission record from the database.
It should be used with caution, as it affects role capabilities and
may impact system access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to delete

# Returns

* `Ok(())` - Successfully deleted the permission
* `Err(anyhow::Error)` - Failed to delete the permission

# Warning

This operation is irreversible. Before deleting a permission, consider:
- Roles with this permission will lose the associated capability
- Relationships in permissions_role table may need to be cleaned up
- System functionality may be affected if critical permissions are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the permission is in use
- Leave orphaned records if cascading deletes are not configured
- Affect user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Assigns a permission to a role.

This function creates an association between a permission and a role,
granting the capability represented by the permission to users who have
the specified role. This is a core operation in the RBAC system for
building role capabilities.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to assign
* `role_id` - Unique identifier of the role to receive the permission

# Returns

* `Ok(())` - Successfully assigned the permission to the role
* `Err(anyhow::Error)` - Failed to assign the permission

# Uniqueness

This function assumes that the combination of `permission_id` and `role_id`
must be unique in the permissions_role table. If this association already
exists, the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, all users who have the specified role will effectively
gain the assigned permission.
Removes a permission from a role.

This function deletes the association between a permission and a role,
revoking the capability represented by the permission from users who have
the specified role. This is used to adjust role capabilities in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to remove
* `role_id` - Unique identifier of the role from which to remove the permission

# Returns

* `Ok(())` - Successfully removed the permission from the role
* `Err(anyhow::Error)` - Failed to remove the permission

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, users who have the specified role will no longer have the
capability granted by this permission, unless they have another role that includes it.

## async fn get_role_permissions

```rust
pub async fn get_role_permissions(
    pool: &Pool<MySql>,
    role_id: i64,
) -> anyhow::Result<Vec<Permission>> {
```

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.
Deletes a permission from the system.

This function permanently removes a permission record from the database.
It should be used with caution, as it affects role capabilities and
may impact system access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to delete

# Returns

* `Ok(())` - Successfully deleted the permission
* `Err(anyhow::Error)` - Failed to delete the permission

# Warning

This operation is irreversible. Before deleting a permission, consider:
- Roles with this permission will lose the associated capability
- Relationships in permissions_role table may need to be cleaned up
- System functionality may be affected if critical permissions are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the permission is in use
- Leave orphaned records if cascading deletes are not configured
- Affect user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Assigns a permission to a role.

This function creates an association between a permission and a role,
granting the capability represented by the permission to users who have
the specified role. This is a core operation in the RBAC system for
building role capabilities.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to assign
* `role_id` - Unique identifier of the role to receive the permission

# Returns

* `Ok(())` - Successfully assigned the permission to the role
* `Err(anyhow::Error)` - Failed to assign the permission

# Uniqueness

This function assumes that the combination of `permission_id` and `role_id`
must be unique in the permissions_role table. If this association already
exists, the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, all users who have the specified role will effectively
gain the assigned permission.
Removes a permission from a role.

This function deletes the association between a permission and a role,
revoking the capability represented by the permission from users who have
the specified role. This is used to adjust role capabilities in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to remove
* `role_id` - Unique identifier of the role from which to remove the permission

# Returns

* `Ok(())` - Successfully removed the permission from the role
* `Err(anyhow::Error)` - Failed to remove the permission

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, users who have the specified role will no longer have the
capability granted by this permission, unless they have another role that includes it.
Retrieves all permissions associated with a specific role.

This function fetches all permissions that have been assigned to a given role.
It's useful for displaying role capabilities or checking the full set of
permissions granted by a particular role.

# Arguments

* `pool` - Database connection pool for executing the query
* `role_id` - Unique identifier of the role whose permissions to retrieve

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions for the role
* `Err(anyhow::Error)` - Failed to fetch role permissions

# Query Details

This function performs a JOIN operation between the permissions and permissions_role
tables to find all permissions associated with the specified role.

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.
Deletes a permission from the system.

This function permanently removes a permission record from the database.
It should be used with caution, as it affects role capabilities and
may impact system access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to delete

# Returns

* `Ok(())` - Successfully deleted the permission
* `Err(anyhow::Error)` - Failed to delete the permission

# Warning

This operation is irreversible. Before deleting a permission, consider:
- Roles with this permission will lose the associated capability
- Relationships in permissions_role table may need to be cleaned up
- System functionality may be affected if critical permissions are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the permission is in use
- Leave orphaned records if cascading deletes are not configured
- Affect user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Assigns a permission to a role.

This function creates an association between a permission and a role,
granting the capability represented by the permission to users who have
the specified role. This is a core operation in the RBAC system for
building role capabilities.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to assign
* `role_id` - Unique identifier of the role to receive the permission

# Returns

* `Ok(())` - Successfully assigned the permission to the role
* `Err(anyhow::Error)` - Failed to assign the permission

# Uniqueness

This function assumes that the combination of `permission_id` and `role_id`
must be unique in the permissions_role table. If this association already
exists, the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, all users who have the specified role will effectively
gain the assigned permission.
Removes a permission from a role.

This function deletes the association between a permission and a role,
revoking the capability represented by the permission from users who have
the specified role. This is used to adjust role capabilities in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to remove
* `role_id` - Unique identifier of the role from which to remove the permission

# Returns

* `Ok(())` - Successfully removed the permission from the role
* `Err(anyhow::Error)` - Failed to remove the permission

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, users who have the specified role will no longer have the
capability granted by this permission, unless they have another role that includes it.
Retrieves all permissions associated with a specific role.

This function fetches all permissions that have been assigned to a given role.
It's useful for displaying role capabilities or checking the full set of
permissions granted by a particular role.

# Arguments

* `pool` - Database connection pool for executing the query
* `role_id` - Unique identifier of the role whose permissions to retrieve

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions for the role
* `Err(anyhow::Error)` - Failed to fetch role permissions

# Query Details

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

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.
Deletes a permission from the system.

This function permanently removes a permission record from the database.
It should be used with caution, as it affects role capabilities and
may impact system access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to delete

# Returns

* `Ok(())` - Successfully deleted the permission
* `Err(anyhow::Error)` - Failed to delete the permission

# Warning

This operation is irreversible. Before deleting a permission, consider:
- Roles with this permission will lose the associated capability
- Relationships in permissions_role table may need to be cleaned up
- System functionality may be affected if critical permissions are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the permission is in use
- Leave orphaned records if cascading deletes are not configured
- Affect user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Assigns a permission to a role.

This function creates an association between a permission and a role,
granting the capability represented by the permission to users who have
the specified role. This is a core operation in the RBAC system for
building role capabilities.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to assign
* `role_id` - Unique identifier of the role to receive the permission

# Returns

* `Ok(())` - Successfully assigned the permission to the role
* `Err(anyhow::Error)` - Failed to assign the permission

# Uniqueness

This function assumes that the combination of `permission_id` and `role_id`
must be unique in the permissions_role table. If this association already
exists, the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, all users who have the specified role will effectively
gain the assigned permission.
Removes a permission from a role.

This function deletes the association between a permission and a role,
revoking the capability represented by the permission from users who have
the specified role. This is used to adjust role capabilities in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to remove
* `role_id` - Unique identifier of the role from which to remove the permission

# Returns

* `Ok(())` - Successfully removed the permission from the role
* `Err(anyhow::Error)` - Failed to remove the permission

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, users who have the specified role will no longer have the
capability granted by this permission, unless they have another role that includes it.
Retrieves all permissions associated with a specific role.

This function fetches all permissions that have been assigned to a given role.
It's useful for displaying role capabilities or checking the full set of
permissions granted by a particular role.

# Arguments

* `pool` - Database connection pool for executing the query
* `role_id` - Unique identifier of the role whose permissions to retrieve

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions for the role
* `Err(anyhow::Error)` - Failed to fetch role permissions

# Query Details

This function performs a JOIN operation between the permissions and permissions_role
tables to find all permissions associated with the specified role.
Assigns a role to a user.

This function creates an association between a user and a role,
granting the user all permissions associated with that role.
This is a core operation in the RBAC system for controlling user access.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user to receive the role
* `role_id` - Unique identifier of the role to assign

# Returns

* `Ok(())` - Successfully assigned the role to the user
* `Err(anyhow::Error)` - Failed to assign the role

# Uniqueness

This function assumes that the combination of `user_id` and `role_id`
must be unique in the role_user table. If this association already exists,
the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, the user will have all permissions associated with
the assigned role, as determined by the permissions_role table.

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.
Deletes a permission from the system.

This function permanently removes a permission record from the database.
It should be used with caution, as it affects role capabilities and
may impact system access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to delete

# Returns

* `Ok(())` - Successfully deleted the permission
* `Err(anyhow::Error)` - Failed to delete the permission

# Warning

This operation is irreversible. Before deleting a permission, consider:
- Roles with this permission will lose the associated capability
- Relationships in permissions_role table may need to be cleaned up
- System functionality may be affected if critical permissions are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the permission is in use
- Leave orphaned records if cascading deletes are not configured
- Affect user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Assigns a permission to a role.

This function creates an association between a permission and a role,
granting the capability represented by the permission to users who have
the specified role. This is a core operation in the RBAC system for
building role capabilities.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to assign
* `role_id` - Unique identifier of the role to receive the permission

# Returns

* `Ok(())` - Successfully assigned the permission to the role
* `Err(anyhow::Error)` - Failed to assign the permission

# Uniqueness

This function assumes that the combination of `permission_id` and `role_id`
must be unique in the permissions_role table. If this association already
exists, the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, all users who have the specified role will effectively
gain the assigned permission.
Removes a permission from a role.

This function deletes the association between a permission and a role,
revoking the capability represented by the permission from users who have
the specified role. This is used to adjust role capabilities in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to remove
* `role_id` - Unique identifier of the role from which to remove the permission

# Returns

* `Ok(())` - Successfully removed the permission from the role
* `Err(anyhow::Error)` - Failed to remove the permission

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, users who have the specified role will no longer have the
capability granted by this permission, unless they have another role that includes it.
Retrieves all permissions associated with a specific role.

This function fetches all permissions that have been assigned to a given role.
It's useful for displaying role capabilities or checking the full set of
permissions granted by a particular role.

# Arguments

* `pool` - Database connection pool for executing the query
* `role_id` - Unique identifier of the role whose permissions to retrieve

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions for the role
* `Err(anyhow::Error)` - Failed to fetch role permissions

# Query Details

This function performs a JOIN operation between the permissions and permissions_role
tables to find all permissions associated with the specified role.
Assigns a role to a user.

This function creates an association between a user and a role,
granting the user all permissions associated with that role.
This is a core operation in the RBAC system for controlling user access.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user to receive the role
* `role_id` - Unique identifier of the role to assign

# Returns

* `Ok(())` - Successfully assigned the role to the user
* `Err(anyhow::Error)` - Failed to assign the role

# Uniqueness

This function assumes that the combination of `user_id` and `role_id`
must be unique in the role_user table. If this association already exists,
the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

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

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.
Deletes a permission from the system.

This function permanently removes a permission record from the database.
It should be used with caution, as it affects role capabilities and
may impact system access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to delete

# Returns

* `Ok(())` - Successfully deleted the permission
* `Err(anyhow::Error)` - Failed to delete the permission

# Warning

This operation is irreversible. Before deleting a permission, consider:
- Roles with this permission will lose the associated capability
- Relationships in permissions_role table may need to be cleaned up
- System functionality may be affected if critical permissions are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the permission is in use
- Leave orphaned records if cascading deletes are not configured
- Affect user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Assigns a permission to a role.

This function creates an association between a permission and a role,
granting the capability represented by the permission to users who have
the specified role. This is a core operation in the RBAC system for
building role capabilities.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to assign
* `role_id` - Unique identifier of the role to receive the permission

# Returns

* `Ok(())` - Successfully assigned the permission to the role
* `Err(anyhow::Error)` - Failed to assign the permission

# Uniqueness

This function assumes that the combination of `permission_id` and `role_id`
must be unique in the permissions_role table. If this association already
exists, the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, all users who have the specified role will effectively
gain the assigned permission.
Removes a permission from a role.

This function deletes the association between a permission and a role,
revoking the capability represented by the permission from users who have
the specified role. This is used to adjust role capabilities in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to remove
* `role_id` - Unique identifier of the role from which to remove the permission

# Returns

* `Ok(())` - Successfully removed the permission from the role
* `Err(anyhow::Error)` - Failed to remove the permission

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, users who have the specified role will no longer have the
capability granted by this permission, unless they have another role that includes it.
Retrieves all permissions associated with a specific role.

This function fetches all permissions that have been assigned to a given role.
It's useful for displaying role capabilities or checking the full set of
permissions granted by a particular role.

# Arguments

* `pool` - Database connection pool for executing the query
* `role_id` - Unique identifier of the role whose permissions to retrieve

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions for the role
* `Err(anyhow::Error)` - Failed to fetch role permissions

# Query Details

This function performs a JOIN operation between the permissions and permissions_role
tables to find all permissions associated with the specified role.
Assigns a role to a user.

This function creates an association between a user and a role,
granting the user all permissions associated with that role.
This is a core operation in the RBAC system for controlling user access.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user to receive the role
* `role_id` - Unique identifier of the role to assign

# Returns

* `Ok(())` - Successfully assigned the role to the user
* `Err(anyhow::Error)` - Failed to assign the role

# Uniqueness

This function assumes that the combination of `user_id` and `role_id`
must be unique in the role_user table. If this association already exists,
the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, the user will have all permissions associated with
the assigned role, as determined by the permissions_role table.
Removes a role from a user.

This function deletes the association between a user and a role,
revoking all permissions granted by that role from the user.
This is used to adjust user access in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user from whom to remove the role
* `role_id` - Unique identifier of the role to remove

# Returns

* `Ok(())` - Successfully removed the role from the user
* `Err(anyhow::Error)` - Failed to remove the role

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, the user will no longer have the permissions granted
by this role, unless they have other roles that include the same permissions.

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.
Deletes a permission from the system.

This function permanently removes a permission record from the database.
It should be used with caution, as it affects role capabilities and
may impact system access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to delete

# Returns

* `Ok(())` - Successfully deleted the permission
* `Err(anyhow::Error)` - Failed to delete the permission

# Warning

This operation is irreversible. Before deleting a permission, consider:
- Roles with this permission will lose the associated capability
- Relationships in permissions_role table may need to be cleaned up
- System functionality may be affected if critical permissions are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the permission is in use
- Leave orphaned records if cascading deletes are not configured
- Affect user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Assigns a permission to a role.

This function creates an association between a permission and a role,
granting the capability represented by the permission to users who have
the specified role. This is a core operation in the RBAC system for
building role capabilities.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to assign
* `role_id` - Unique identifier of the role to receive the permission

# Returns

* `Ok(())` - Successfully assigned the permission to the role
* `Err(anyhow::Error)` - Failed to assign the permission

# Uniqueness

This function assumes that the combination of `permission_id` and `role_id`
must be unique in the permissions_role table. If this association already
exists, the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, all users who have the specified role will effectively
gain the assigned permission.
Removes a permission from a role.

This function deletes the association between a permission and a role,
revoking the capability represented by the permission from users who have
the specified role. This is used to adjust role capabilities in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to remove
* `role_id` - Unique identifier of the role from which to remove the permission

# Returns

* `Ok(())` - Successfully removed the permission from the role
* `Err(anyhow::Error)` - Failed to remove the permission

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, users who have the specified role will no longer have the
capability granted by this permission, unless they have another role that includes it.
Retrieves all permissions associated with a specific role.

This function fetches all permissions that have been assigned to a given role.
It's useful for displaying role capabilities or checking the full set of
permissions granted by a particular role.

# Arguments

* `pool` - Database connection pool for executing the query
* `role_id` - Unique identifier of the role whose permissions to retrieve

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions for the role
* `Err(anyhow::Error)` - Failed to fetch role permissions

# Query Details

This function performs a JOIN operation between the permissions and permissions_role
tables to find all permissions associated with the specified role.
Assigns a role to a user.

This function creates an association between a user and a role,
granting the user all permissions associated with that role.
This is a core operation in the RBAC system for controlling user access.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user to receive the role
* `role_id` - Unique identifier of the role to assign

# Returns

* `Ok(())` - Successfully assigned the role to the user
* `Err(anyhow::Error)` - Failed to assign the role

# Uniqueness

This function assumes that the combination of `user_id` and `role_id`
must be unique in the role_user table. If this association already exists,
the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, the user will have all permissions associated with
the assigned role, as determined by the permissions_role table.
Removes a role from a user.

This function deletes the association between a user and a role,
revoking all permissions granted by that role from the user.
This is used to adjust user access in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user from whom to remove the role
* `role_id` - Unique identifier of the role to remove

# Returns

* `Ok(())` - Successfully removed the role from the user
* `Err(anyhow::Error)` - Failed to remove the role

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, the user will no longer have the permissions granted
by this role, unless they have other roles that include the same permissions.

## async fn get_user_roles

```rust
pub async fn get_user_roles(pool: &Pool<MySql>, user_id: i64) -> anyhow::Result<Vec<Role>> {
```

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.
Deletes a permission from the system.

This function permanently removes a permission record from the database.
It should be used with caution, as it affects role capabilities and
may impact system access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to delete

# Returns

* `Ok(())` - Successfully deleted the permission
* `Err(anyhow::Error)` - Failed to delete the permission

# Warning

This operation is irreversible. Before deleting a permission, consider:
- Roles with this permission will lose the associated capability
- Relationships in permissions_role table may need to be cleaned up
- System functionality may be affected if critical permissions are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the permission is in use
- Leave orphaned records if cascading deletes are not configured
- Affect user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Assigns a permission to a role.

This function creates an association between a permission and a role,
granting the capability represented by the permission to users who have
the specified role. This is a core operation in the RBAC system for
building role capabilities.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to assign
* `role_id` - Unique identifier of the role to receive the permission

# Returns

* `Ok(())` - Successfully assigned the permission to the role
* `Err(anyhow::Error)` - Failed to assign the permission

# Uniqueness

This function assumes that the combination of `permission_id` and `role_id`
must be unique in the permissions_role table. If this association already
exists, the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, all users who have the specified role will effectively
gain the assigned permission.
Removes a permission from a role.

This function deletes the association between a permission and a role,
revoking the capability represented by the permission from users who have
the specified role. This is used to adjust role capabilities in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to remove
* `role_id` - Unique identifier of the role from which to remove the permission

# Returns

* `Ok(())` - Successfully removed the permission from the role
* `Err(anyhow::Error)` - Failed to remove the permission

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, users who have the specified role will no longer have the
capability granted by this permission, unless they have another role that includes it.
Retrieves all permissions associated with a specific role.

This function fetches all permissions that have been assigned to a given role.
It's useful for displaying role capabilities or checking the full set of
permissions granted by a particular role.

# Arguments

* `pool` - Database connection pool for executing the query
* `role_id` - Unique identifier of the role whose permissions to retrieve

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions for the role
* `Err(anyhow::Error)` - Failed to fetch role permissions

# Query Details

This function performs a JOIN operation between the permissions and permissions_role
tables to find all permissions associated with the specified role.
Assigns a role to a user.

This function creates an association between a user and a role,
granting the user all permissions associated with that role.
This is a core operation in the RBAC system for controlling user access.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user to receive the role
* `role_id` - Unique identifier of the role to assign

# Returns

* `Ok(())` - Successfully assigned the role to the user
* `Err(anyhow::Error)` - Failed to assign the role

# Uniqueness

This function assumes that the combination of `user_id` and `role_id`
must be unique in the role_user table. If this association already exists,
the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, the user will have all permissions associated with
the assigned role, as determined by the permissions_role table.
Removes a role from a user.

This function deletes the association between a user and a role,
revoking all permissions granted by that role from the user.
This is used to adjust user access in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user from whom to remove the role
* `role_id` - Unique identifier of the role to remove

# Returns

* `Ok(())` - Successfully removed the role from the user
* `Err(anyhow::Error)` - Failed to remove the role

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, the user will no longer have the permissions granted
by this role, unless they have other roles that include the same permissions.
Retrieves all roles assigned to a specific user.

This function fetches all roles that have been assigned to a given user.
It's useful for displaying user roles or checking role-based access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user whose roles to retrieve

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles for the user
* `Err(anyhow::Error)` - Failed to fetch user roles

# Query Details

This function performs a JOIN operation between the roles and role_user
tables to find all roles associated with the specified user.

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.
Deletes a permission from the system.

This function permanently removes a permission record from the database.
It should be used with caution, as it affects role capabilities and
may impact system access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to delete

# Returns

* `Ok(())` - Successfully deleted the permission
* `Err(anyhow::Error)` - Failed to delete the permission

# Warning

This operation is irreversible. Before deleting a permission, consider:
- Roles with this permission will lose the associated capability
- Relationships in permissions_role table may need to be cleaned up
- System functionality may be affected if critical permissions are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the permission is in use
- Leave orphaned records if cascading deletes are not configured
- Affect user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Assigns a permission to a role.

This function creates an association between a permission and a role,
granting the capability represented by the permission to users who have
the specified role. This is a core operation in the RBAC system for
building role capabilities.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to assign
* `role_id` - Unique identifier of the role to receive the permission

# Returns

* `Ok(())` - Successfully assigned the permission to the role
* `Err(anyhow::Error)` - Failed to assign the permission

# Uniqueness

This function assumes that the combination of `permission_id` and `role_id`
must be unique in the permissions_role table. If this association already
exists, the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, all users who have the specified role will effectively
gain the assigned permission.
Removes a permission from a role.

This function deletes the association between a permission and a role,
revoking the capability represented by the permission from users who have
the specified role. This is used to adjust role capabilities in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to remove
* `role_id` - Unique identifier of the role from which to remove the permission

# Returns

* `Ok(())` - Successfully removed the permission from the role
* `Err(anyhow::Error)` - Failed to remove the permission

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, users who have the specified role will no longer have the
capability granted by this permission, unless they have another role that includes it.
Retrieves all permissions associated with a specific role.

This function fetches all permissions that have been assigned to a given role.
It's useful for displaying role capabilities or checking the full set of
permissions granted by a particular role.

# Arguments

* `pool` - Database connection pool for executing the query
* `role_id` - Unique identifier of the role whose permissions to retrieve

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions for the role
* `Err(anyhow::Error)` - Failed to fetch role permissions

# Query Details

This function performs a JOIN operation between the permissions and permissions_role
tables to find all permissions associated with the specified role.
Assigns a role to a user.

This function creates an association between a user and a role,
granting the user all permissions associated with that role.
This is a core operation in the RBAC system for controlling user access.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user to receive the role
* `role_id` - Unique identifier of the role to assign

# Returns

* `Ok(())` - Successfully assigned the role to the user
* `Err(anyhow::Error)` - Failed to assign the role

# Uniqueness

This function assumes that the combination of `user_id` and `role_id`
must be unique in the role_user table. If this association already exists,
the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, the user will have all permissions associated with
the assigned role, as determined by the permissions_role table.
Removes a role from a user.

This function deletes the association between a user and a role,
revoking all permissions granted by that role from the user.
This is used to adjust user access in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user from whom to remove the role
* `role_id` - Unique identifier of the role to remove

# Returns

* `Ok(())` - Successfully removed the role from the user
* `Err(anyhow::Error)` - Failed to remove the role

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, the user will no longer have the permissions granted
by this role, unless they have other roles that include the same permissions.
Retrieves all roles assigned to a specific user.

This function fetches all roles that have been assigned to a given user.
It's useful for displaying user roles or checking role-based access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user whose roles to retrieve

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles for the user
* `Err(anyhow::Error)` - Failed to fetch user roles

# Query Details

This function performs a JOIN operation between the roles and role_user
tables to find all roles associated with the specified user.

## async fn get_user_permissions

```rust
pub async fn get_user_permissions(
    pool: &Pool<MySql>,
    user_id: i64,
) -> anyhow::Result<Vec<Permission>> {
```

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.
Deletes a permission from the system.

This function permanently removes a permission record from the database.
It should be used with caution, as it affects role capabilities and
may impact system access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to delete

# Returns

* `Ok(())` - Successfully deleted the permission
* `Err(anyhow::Error)` - Failed to delete the permission

# Warning

This operation is irreversible. Before deleting a permission, consider:
- Roles with this permission will lose the associated capability
- Relationships in permissions_role table may need to be cleaned up
- System functionality may be affected if critical permissions are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the permission is in use
- Leave orphaned records if cascading deletes are not configured
- Affect user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Assigns a permission to a role.

This function creates an association between a permission and a role,
granting the capability represented by the permission to users who have
the specified role. This is a core operation in the RBAC system for
building role capabilities.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to assign
* `role_id` - Unique identifier of the role to receive the permission

# Returns

* `Ok(())` - Successfully assigned the permission to the role
* `Err(anyhow::Error)` - Failed to assign the permission

# Uniqueness

This function assumes that the combination of `permission_id` and `role_id`
must be unique in the permissions_role table. If this association already
exists, the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, all users who have the specified role will effectively
gain the assigned permission.
Removes a permission from a role.

This function deletes the association between a permission and a role,
revoking the capability represented by the permission from users who have
the specified role. This is used to adjust role capabilities in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to remove
* `role_id` - Unique identifier of the role from which to remove the permission

# Returns

* `Ok(())` - Successfully removed the permission from the role
* `Err(anyhow::Error)` - Failed to remove the permission

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, users who have the specified role will no longer have the
capability granted by this permission, unless they have another role that includes it.
Retrieves all permissions associated with a specific role.

This function fetches all permissions that have been assigned to a given role.
It's useful for displaying role capabilities or checking the full set of
permissions granted by a particular role.

# Arguments

* `pool` - Database connection pool for executing the query
* `role_id` - Unique identifier of the role whose permissions to retrieve

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions for the role
* `Err(anyhow::Error)` - Failed to fetch role permissions

# Query Details

This function performs a JOIN operation between the permissions and permissions_role
tables to find all permissions associated with the specified role.
Assigns a role to a user.

This function creates an association between a user and a role,
granting the user all permissions associated with that role.
This is a core operation in the RBAC system for controlling user access.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user to receive the role
* `role_id` - Unique identifier of the role to assign

# Returns

* `Ok(())` - Successfully assigned the role to the user
* `Err(anyhow::Error)` - Failed to assign the role

# Uniqueness

This function assumes that the combination of `user_id` and `role_id`
must be unique in the role_user table. If this association already exists,
the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, the user will have all permissions associated with
the assigned role, as determined by the permissions_role table.
Removes a role from a user.

This function deletes the association between a user and a role,
revoking all permissions granted by that role from the user.
This is used to adjust user access in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user from whom to remove the role
* `role_id` - Unique identifier of the role to remove

# Returns

* `Ok(())` - Successfully removed the role from the user
* `Err(anyhow::Error)` - Failed to remove the role

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, the user will no longer have the permissions granted
by this role, unless they have other roles that include the same permissions.
Retrieves all roles assigned to a specific user.

This function fetches all roles that have been assigned to a given user.
It's useful for displaying user roles or checking role-based access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user whose roles to retrieve

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles for the user
* `Err(anyhow::Error)` - Failed to fetch user roles

# Query Details

This function performs a JOIN operation between the roles and role_user
tables to find all roles associated with the specified user.
Retrieves all permissions effectively granted to a specific user.

This function computes the complete set of permissions a user has based on
all their assigned roles. It eliminates duplicate permissions when a user
has multiple roles that grant the same permission.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user whose permissions to retrieve

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of user permissions
* `Err(anyhow::Error)` - Failed to fetch user permissions

# Query Details

This function performs multiple JOIN operations across the permissions,
permissions_role, and role_user tables to calculate the effective permissions
for a user based on all their assigned roles.

# Performance Considerations

This query can be relatively expensive in systems with many roles and permissions.
Consider caching the results when appropriate, especially for frequently accessed users.

Retrieves all roles in the system, ordered by creation time.

This function fetches all role records from the database, with
the most recently created roles first. It provides a complete view
of all roles defined in the system.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles
* `Err(anyhow::Error)` - Failed to fetch roles

# Use Cases

Common use cases include:
- Administrative interfaces for role management
- Role selection dropdowns in user management interfaces
- System audit and compliance reporting
Retrieves a specific role by its unique identifier.

This function fetches detailed information about a single role record.
It's typically used when specific role details are needed, such as
for displaying role information or editing role properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to retrieve

# Returns

* `Ok(Role)` - Successfully retrieved role information
* `Err(anyhow::Error)` - Failed to fetch role (including if not found)

# Error Handling

Returns an error if no role with the given ID exists or if a database
error occurs during the query execution.
Creates a new role in the system.

This function inserts a new role record with the provided name and description.
Roles are a fundamental component of the role-based access control (RBAC) system,
used to group related permissions and assign them to users.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new role (should be unique and descriptive)
* `description` - Optional description explaining the role's purpose

# Returns

* `Ok(Role)` - Successfully created role record
* `Err(anyhow::Error)` - Failed to create role record

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a role doesn't automatically assign any permissions to it.
Use `assign_permission_to_role` to associate permissions with the newly created role.
Updates an existing role's information.

This function modifies a role record with the provided name and/or description.
It supports partial updates, allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to update
* `name` - Optional new name for the role
* `description` - Optional new description for the role

# Returns

* `Ok(Role)` - Successfully updated role record
* `Err(anyhow::Error)` - Failed to update role

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters are provided.
Only the fields specified with Some values will be updated, while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Deletes a role from the system.

This function permanently removes a role record from the database.
It should be used with caution, as it affects user permissions and
may impact system access for users with this role.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the role to delete

# Returns

* `Ok(())` - Successfully deleted the role
* `Err(anyhow::Error)` - Failed to delete the role

# Warning

This operation is irreversible. Before deleting a role, consider:
- Users with this role will lose the associated permissions
- Relationships in role_user and permissions_role tables may need to be cleaned up
- System functionality may be affected if critical roles are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the role is in use
- Leave orphaned records if cascading deletes are not configured
- Remove user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Retrieves all permissions in the system, ordered by ID.

This function fetches all permission records from the database, providing
a complete view of all defined permissions in the system. The results are
ordered by ID in ascending order, which typically reflects the order in
which permissions were created.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
* `Err(anyhow::Error)` - Failed to fetch permissions

# Use Cases

Common use cases include:
- Administrative interfaces for permission management
- Permission assignment interfaces when configuring roles
- System audit and compliance reporting
Retrieves a specific permission by its unique identifier.

This function fetches detailed information about a single permission record.
It's typically used when specific permission details are needed, such as
for displaying permission information or checking permission properties.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to retrieve

# Returns

* `Ok(Permission)` - Successfully retrieved permission information
* `Err(anyhow::Error)` - Failed to fetch permission (including if not found)

# Error Handling

Returns an error if no permission with the given ID exists or if a database
error occurs during the query execution.
Creates a new permission in the system.

This function inserts a new permission record with the provided name,
description, and resource type. Permissions are a fundamental component
of the role-based access control (RBAC) system, representing specific
actions that can be performed on system resources.

# Arguments

* `pool` - Database connection pool for executing the query
* `name` - Name of the new permission (should be unique and descriptive)
* `description` - Optional description explaining the permission's purpose
* `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")

# Returns

* `Ok(Permission)` - Successfully created permission record
* `Err(anyhow::Error)` - Failed to create permission record

# Permission Naming

Permission names are typically formatted as verb-noun pairs describing an action
on a resource type, such as "create-app", "read-user", or "deploy-application".

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

Creating a permission doesn't automatically assign it to any roles.
Use `assign_permission_to_role` to associate the permission with roles.
Updates an existing permission's information.

This function modifies a permission record with the provided name,
description, and/or resource type. It supports partial updates,
allowing you to update only the fields that need changing.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to update
* `name` - Optional new name for the permission
* `description` - Optional new description for the permission
* `resource_type` - Optional new resource type for the permission

# Returns

* `Ok(Permission)` - Successfully updated permission record
* `Err(anyhow::Error)` - Failed to update permission

# Dynamic Query Building

This function dynamically builds an SQL query based on which parameters
are provided. Only the fields specified with Some values will be updated,
while None values are ignored.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Important

Changing a permission's properties may affect the behavior of the RBAC system.
Consider the impact on existing roles and users before making changes,
especially to the name or resource_type fields.
Deletes a permission from the system.

This function permanently removes a permission record from the database.
It should be used with caution, as it affects role capabilities and
may impact system access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `id` - Unique identifier of the permission to delete

# Returns

* `Ok(())` - Successfully deleted the permission
* `Err(anyhow::Error)` - Failed to delete the permission

# Warning

This operation is irreversible. Before deleting a permission, consider:
- Roles with this permission will lose the associated capability
- Relationships in permissions_role table may need to be cleaned up
- System functionality may be affected if critical permissions are removed

# Important

Depending on the database schema, this operation may:
- Fail if foreign key constraints are enforced and the permission is in use
- Leave orphaned records if cascading deletes are not configured
- Affect user access to system features

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.
Assigns a permission to a role.

This function creates an association between a permission and a role,
granting the capability represented by the permission to users who have
the specified role. This is a core operation in the RBAC system for
building role capabilities.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to assign
* `role_id` - Unique identifier of the role to receive the permission

# Returns

* `Ok(())` - Successfully assigned the permission to the role
* `Err(anyhow::Error)` - Failed to assign the permission

# Uniqueness

This function assumes that the combination of `permission_id` and `role_id`
must be unique in the permissions_role table. If this association already
exists, the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, all users who have the specified role will effectively
gain the assigned permission.
Removes a permission from a role.

This function deletes the association between a permission and a role,
revoking the capability represented by the permission from users who have
the specified role. This is used to adjust role capabilities in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `permission_id` - Unique identifier of the permission to remove
* `role_id` - Unique identifier of the role from which to remove the permission

# Returns

* `Ok(())` - Successfully removed the permission from the role
* `Err(anyhow::Error)` - Failed to remove the permission

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, users who have the specified role will no longer have the
capability granted by this permission, unless they have another role that includes it.
Retrieves all permissions associated with a specific role.

This function fetches all permissions that have been assigned to a given role.
It's useful for displaying role capabilities or checking the full set of
permissions granted by a particular role.

# Arguments

* `pool` - Database connection pool for executing the query
* `role_id` - Unique identifier of the role whose permissions to retrieve

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of permissions for the role
* `Err(anyhow::Error)` - Failed to fetch role permissions

# Query Details

This function performs a JOIN operation between the permissions and permissions_role
tables to find all permissions associated with the specified role.
Assigns a role to a user.

This function creates an association between a user and a role,
granting the user all permissions associated with that role.
This is a core operation in the RBAC system for controlling user access.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user to receive the role
* `role_id` - Unique identifier of the role to assign

# Returns

* `Ok(())` - Successfully assigned the role to the user
* `Err(anyhow::Error)` - Failed to assign the role

# Uniqueness

This function assumes that the combination of `user_id` and `role_id`
must be unique in the role_user table. If this association already exists,
the operation will fail with a unique constraint violation.

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, the user will have all permissions associated with
the assigned role, as determined by the permissions_role table.
Removes a role from a user.

This function deletes the association between a user and a role,
revoking all permissions granted by that role from the user.
This is used to adjust user access in the RBAC system.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user from whom to remove the role
* `role_id` - Unique identifier of the role to remove

# Returns

* `Ok(())` - Successfully removed the role from the user
* `Err(anyhow::Error)` - Failed to remove the role

# Transaction Handling

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

# Note

After this operation, the user will no longer have the permissions granted
by this role, unless they have other roles that include the same permissions.
Retrieves all roles assigned to a specific user.

This function fetches all roles that have been assigned to a given user.
It's useful for displaying user roles or checking role-based access control.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user whose roles to retrieve

# Returns

* `Ok(Vec<Role>)` - Successfully retrieved list of roles for the user
* `Err(anyhow::Error)` - Failed to fetch user roles

# Query Details

This function performs a JOIN operation between the roles and role_user
tables to find all roles associated with the specified user.
Retrieves all permissions effectively granted to a specific user.

This function computes the complete set of permissions a user has based on
all their assigned roles. It eliminates duplicate permissions when a user
has multiple roles that grant the same permission.

# Arguments

* `pool` - Database connection pool for executing the query
* `user_id` - Unique identifier of the user whose permissions to retrieve

# Returns

* `Ok(Vec<Permission>)` - Successfully retrieved list of user permissions
* `Err(anyhow::Error)` - Failed to fetch user permissions

# Query Details

This function performs multiple JOIN operations across the permissions,
permissions_role, and role_user tables to calculate the effective permissions
for a user based on all their assigned roles.

# Performance Considerations

This query can be relatively expensive in systems with many roles and permissions.
Consider caching the results when appropriate, especially for frequently accessed users.

