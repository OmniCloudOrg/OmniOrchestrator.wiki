# deploy (src/api/v1)

Path: `src/api/v1/deploy.rs`

## Table of Contents

* [struct DeployPermissions](#deploypermissions)
* [fn deploy_permissions](#deploy_permissions)

## Public Items

### struct DeployPermissions

```rust
pub struct DeployPermissions {
    max_file_count: u64,
}
```

#### Fields/Variants

* `max_file_count: u64`

### fn deploy_permissions

```rust
pub fn deploy_permissions() -> Result<rocket::serde::json::Json<DeployPermissions>, Status> {
    // ... implementation
}
```

