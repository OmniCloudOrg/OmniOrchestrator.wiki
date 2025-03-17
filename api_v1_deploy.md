# deploy (src/api/v1)

Path: `src/api/v1/deploy.rs`

## Table of Contents

* [struct DeployPermissions](#struct-DeployPermissions)
* [fn deploy_permissions](#fn-deploy_permissions)

## Public Items

### struct DeployPermissions

#### Definition

```rust
pub struct DeployPermissions {
    max_file_count: u64,
}
```

### fn deploy_permissions

#### Definition

```rust
pub fn deploy_permissions() -> Result<rocket::serde::json::Json<DeployPermissions>, Status> {
    Ok(rocket::serde::json::Json(DeployPermissions::default()))
}
    // ... function body
}
```

