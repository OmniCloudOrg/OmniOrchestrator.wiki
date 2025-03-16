# user (src/db/v1/queries)

Path: `src/db/v1/queries/user.rs`

## Table of Contents

* [async fn list_users](#async-fn-list_users)
* [async fn get_user_by_id](#async-fn-get_user_by_id)
* [async fn get_user_by_email](#async-fn-get_user_by_email)
* [async fn create_user](#async-fn-create_user)
* [async fn update_user](#async-fn-update_user)
* [async fn delete_user](#async-fn-delete_user)
* [async fn login_user](#async-fn-login_user)

# Public Items

## async fn list_users

```rust
pub async fn list_users(pool: &Pool<MySql>) -> anyhow::Result<Vec<User>> {
```

Common use cases include:
- Administrative dashboards showing all system users
- User management interfaces
- User activity reports and analytics

## async fn get_user_by_id

```rust
pub async fn get_user_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<User> {
```

Returns an error if no user with the given ID exists or if a database
error occurs during the query execution.

## async fn get_user_by_email

```rust
pub async fn get_user_by_email(pool: &Pool<MySql>, email: &str) -> anyhow::Result<User> {
```

This function assumes email addresses are unique in the system. If your
database schema does not enforce this constraint, it's possible to retrieve
multiple users with the same email, in which case this function would return
the first match.

## async fn create_user

```rust
pub async fn create_user(
    pool: &Pool<MySql>,
    email: &str,
    name: &str,
    password: &str, // Should be pre-hashed
    salt: &str,
) -> anyhow::Result<User> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn update_user

```rust
pub async fn update_user(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    email: Option<&str>,
    active: Option<bool>,
) -> anyhow::Result<User> {
```

This function does not support updating passwords. Password updates should be
handled by a dedicated function with appropriate security measures.

## async fn delete_user

```rust
pub async fn delete_user(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn login_user

```rust
pub async fn login_user(
    pool: &Pool<MySql>,
    email: &str,
    password: &str, // Should be pre-hashed
) -> anyhow::Result<User> {
```

For security reasons, this function provides a generic error message
regardless of whether the email wasn't found or the password was incorrect.
This prevents information leakage about existing email addresses.

