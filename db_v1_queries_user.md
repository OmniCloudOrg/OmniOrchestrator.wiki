# user (src/db/v1/queries)

Path: `src/db/v1/queries/user.rs`

## Table of Contents

* [async fn list_users](#list_users)
* [async fn get_user_by_id](#get_user_by_id)
* [async fn get_user_by_email](#get_user_by_email)
* [async fn create_user](#create_user)
* [async fn update_user](#update_user)
* [async fn delete_user](#delete_user)
* [async fn login_user](#login_user)

## Public Items

### async fn list_users

Retrieves all users in the system, ordered by creation time.This function fetches all user records from the database, withthe most recently created users first. It provides a complete viewof all users registered in the system.# Arguments* `pool` - Database connection pool for executing the query# Returns* `Ok(Vec<User>)` - Successfully retrieved list of users* `Err(anyhow::Error)` - Failed to fetch users# Use CasesCommon use cases include:- Administrative dashboards showing all system users- User management interfaces- User activity reports and analytics

```rust
pub async fn list_users(pool: &Pool<MySql>) -> anyhow::Result<Vec<User>> {
    let users = sqlx::query_as::<_, User>("SELECT * FROM users ORDER BY created_at DESC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch users")?;
```

### async fn get_user_by_id

Retrieves a specific user by their unique identifier.This function fetches detailed information about a single user record.It's typically used when specific user details are needed, such asfor displaying user profiles or performing user-specific operations.# Arguments* `pool` - Database connection pool for executing the query* `id` - Unique identifier of the user to retrieve# Returns* `Ok(User)` - Successfully retrieved user information* `Err(anyhow::Error)` - Failed to fetch user (including if not found)# Error HandlingReturns an error if no user with the given ID exists or if a databaseerror occurs during the query execution.

```rust
pub async fn get_user_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<User> {
    let user = sqlx::query_as::<_, User>("SELECT * FROM users WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch user")?;
```

### async fn get_user_by_email

Retrieves a user by their email address.This function fetches a user record based on their email address, whichserves as a unique identifier in many authentication and user managementscenarios. It's commonly used during login processes and for email verification.# Arguments* `pool` - Database connection pool for executing the query* `email` - Email address of the user to retrieve# Returns* `Ok(User)` - Successfully retrieved user information* `Err(anyhow::Error)` - Failed to fetch user (including if not found)# Error HandlingReturns an error if no user with the given email exists or if a databaseerror occurs during the query execution.# NoteThis function assumes email addresses are unique in the system. If yourdatabase schema does not enforce this constraint, it's possible to retrievemultiple users with the same email, in which case this function would returnthe first match.

```rust
pub async fn get_user_by_email(pool: &Pool<MySql>, email: &str) -> anyhow::Result<User> {
    let user = sqlx::query_as::<_, User>("SELECT * FROM users WHERE email = ?")
        .bind(email)
        .fetch_one(pool)
        .await
        .context("Failed to fetch user by email")?;
```

### async fn create_user

Creates a new user in the system.This function inserts a new user record with the provided information.New users are created with the 'active' flag set to true by default.# Arguments* `pool` - Database connection pool for executing the query* `email` - User's email address (must be unique)* `name` - User's display name* `password` - User's password (should be pre-hashed for security)* `salt` - Cryptographic salt used in the password hashing process# Returns* `Ok(User)` - Successfully created user record* `Err(anyhow::Error)` - Failed to create user record# Security ConsiderationsThis function expects the password to be pre-hashed before being passed in.It does not perform any password hashing itself, as this is typically handledby a higher-level security service. Never pass plain text passwords to this function.# Transaction HandlingThis function uses a database transaction to ensure atomicity of the operation.If any part of the operation fails, the entire operation is rolled back.

```rust
pub async fn create_user(
    pool: &Pool<MySql>,
    email: &str,
    name: &str,
    password: &str, // Should be pre-hashed
    salt: &str,
```

### async fn update_user

Updates an existing user's information.This function modifies a user record with the provided information.It supports partial updates, allowing you to update only the fields that need changing.# Arguments* `pool` - Database connection pool for executing the query* `id` - Unique identifier of the user to update* `name` - Optional new name for the user* `email` - Optional new email address for the user* `active` - Optional new active status for the user# Returns* `Ok(User)` - Successfully updated user record* `Err(anyhow::Error)` - Failed to update user# Dynamic Query BuildingThis function dynamically builds an SQL query based on which parameters are provided.Only the fields specified with Some values will be updated, while None values are ignored.# Transaction HandlingThis function uses a database transaction to ensure atomicity of the operation.If any part of the operation fails, the entire operation is rolled back.# NoteThis function does not support updating passwords. Password updates should behandled by a dedicated function with appropriate security measures.

```rust
pub async fn update_user(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    email: Option<&str>,
    active: Option<bool>,
```

### async fn delete_user

Deletes a user from the system.This function permanently removes a user record from the database.It should be used with caution, as it typically has significant implicationsfor data integrity and user experience.# Arguments* `pool` - Database connection pool for executing the query* `id` - Unique identifier of the user to delete# Returns* `Ok(())` - Successfully deleted the user* `Err(anyhow::Error)` - Failed to delete the user# WarningThis operation is irreversible. Consider the implications before deletingusers, especially those with existing data or relationships in the system.For many applications, it may be preferable to deactivate users by settingtheir 'active' flag to false rather than deleting them completely.# ImportantThis function only deletes the user record itself. It does not cascadedelete related records such as user roles, permissions, or content createdby the user. Consider implementing cascading delete logic or foreign keyconstraints if needed.# Transaction HandlingThis function uses a database transaction to ensure atomicity of the operation.If any part of the operation fails, the entire operation is rolled back.

```rust
pub async fn delete_user(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### async fn login_user

Authenticates a user using email and password.This function attempts to retrieve a user record with the provided emailand hashed password combination. It's used during login processes to verify user credentials.# Arguments* `pool` - Database connection pool for executing the query* `email` - Email address entered by the user* `password` - Password entered by the user (should be pre-hashed)# Returns* `Ok(User)` - Successfully authenticated user* `Err(anyhow::Error)` - Authentication failed or user doesn't exist# Security ConsiderationsThis function expects the password to be pre-hashed before being passed in.It does not perform any password hashing itself, as this is typically handledby a higher-level security service that:1. Retrieves the user and their salt using `get_user_by_email`2. Uses the salt to hash the provided password3. Calls this function with the properly hashed password# Error HandlingFor security reasons, this function provides a generic error messageregardless of whether the email wasn't found or the password was incorrect.This prevents information leakage about existing email addresses.

```rust
pub async fn login_user(
    pool: &Pool<MySql>,
    email: &str,
    password: &str, // Should be pre-hashed
) -> anyhow::Result<User> {
    // ... implementation
}
```

## All Public Items

### async fn list_users

```rust
pub async fn list_users(pool: &Pool<MySql>) -> anyhow::Result<Vec<User>> {
    let users = sqlx::query_as::<_, User>("SELECT * FROM users ORDER BY created_at DESC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch users")?;
```

### async fn get_user_by_id

```rust
pub async fn get_user_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<User> {
    let user = sqlx::query_as::<_, User>("SELECT * FROM users WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch user")?;
```

### async fn get_user_by_email

```rust
pub async fn get_user_by_email(pool: &Pool<MySql>, email: &str) -> anyhow::Result<User> {
    let user = sqlx::query_as::<_, User>("SELECT * FROM users WHERE email = ?")
        .bind(email)
        .fetch_one(pool)
        .await
        .context("Failed to fetch user by email")?;
```

### async fn create_user

```rust
pub async fn create_user(
    pool: &Pool<MySql>,
    email: &str,
    name: &str,
    password: &str, // Should be pre-hashed
    salt: &str,
```

### async fn update_user

```rust
pub async fn update_user(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    email: Option<&str>,
    active: Option<bool>,
```

### async fn delete_user

```rust
pub async fn delete_user(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;
```

### async fn login_user

```rust
pub async fn login_user(
    pool: &Pool<MySql>,
    email: &str,
    password: &str, // Should be pre-hashed
) -> anyhow::Result<User> {
    // ... implementation
}
```

