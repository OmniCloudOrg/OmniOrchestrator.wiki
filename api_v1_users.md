# users (src/api/v1)

Path: `src/api/v1/users.rs`

## Table of Contents

* [async fn handle_create_user](#async-fn-handle_create_user)
* [async fn handle_login](#async-fn-handle_login)
* [async fn get_current_user](#async-fn-get_current_user)

## Public Items

### async fn handle_create_user

#### Definition

```rust
pub async fn handle_create_user(pool: &State<Pool>, data: String) -> Custom<String> {
    let data = match serde_json5::from_str::<serde_json::Value>(&data) {
    // ... function body
}
```

### async fn handle_login

#### Definition

```rust
pub async fn handle_login(pool: &State<Pool>, data: String) -> Custom<String> {
    let data = match serde_json5::from_str::<serde_json::Value>(&data) {
    // ... function body
}
```

### async fn get_current_user

#### Definition

```rust
pub async fn get_current_user(user: User) -> Result<rocket::serde::json::Value, Status> {
    Ok(json!(user))
}
    // ... function body
}
```

