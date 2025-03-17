# users (src/api/v1)

Path: `src/api/v1/users.rs`

## Table of Contents

* [async fn handle_create_user](#handle_create_user)
* [async fn handle_login](#handle_login)

## Public Items

## All Public Items

### async fn handle_create_user

```rust
pub async fn handle_create_user(pool: &State<Pool>, data: String) -> Custom<String> {
    let data = match serde_json::from_str::<serde_json::Value>(&data) {
    // ... implementation
}
```

### async fn handle_login

```rust
pub async fn handle_login(pool: &State<Pool>, data: String) -> Custom<String> {
    let data = match serde_json::from_str::<serde_json::Value>(&data) {
    // ... implementation
}
```

