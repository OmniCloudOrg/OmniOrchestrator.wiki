# users (src/api/v1)

Path: `src/api/v1/users.rs`

## Public Items

* `pub async fn handle_create_user`
* `pub async fn handle_login`

## Public API Reference

### async fn handle_create_user(pool: &State<Pool>, da...

```rust
pub async fn handle_create_user(pool: &State<Pool>, data: String) -> Custom<String> {
    let data = match serde_json::from_str::<serde_json::Value>(&data) {
        Ok(d) => d,
        Err(_) => return Custom(Status::BadRequest, String::from("Not a valid JSON object")),
    };
```

### async fn handle_login(pool: &State<Pool>, data: St...

```rust
pub async fn handle_login(pool: &State<Pool>, data: String) -> Custom<String> {
    let data = match serde_json::from_str::<serde_json::Value>(&data) {
        Ok(d) => d,
        Err(_) => return Custom(Status::BadRequest, String::from("Not a valid JSON object")),
    };
```

