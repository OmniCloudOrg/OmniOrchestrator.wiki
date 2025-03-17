# deploy (src/api/v1)

Path: `src/api/v1/deploy.rs`

## Public Items

* `pub struct DeployPermissions `
* `pub fn deploy_permissions`

## Public API Reference

### struct DeployPermissions {
    max_file_count: u64...

```rust
pub struct DeployPermissions { ... }
```

### fn deploy_permissions() -> Result<rocket::serde::j...

```rust
pub fn deploy_permissions() -> Result<rocket::serde::json::Json<DeployPermissions>, Status> {
    Ok(rocket::serde::json::Json(DeployPermissions::default()))
}
```

