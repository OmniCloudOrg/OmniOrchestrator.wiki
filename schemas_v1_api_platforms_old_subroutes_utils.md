# utils (src/schemas/v1/api/platforms_old/subroutes)

Path: `src/schemas/v1/api/platforms_old/subroutes/utils.rs`

## Table of Contents

* [fn update_host_status](#fn-update_host_status)
* [fn update_host_services](#fn-update_host_services)

## Public Items

### fn update_host_status

#### Definition

```rust
pub fn update_host_status(
    cloud_name: &str,
    host_name: &str,
    status: &str,
    current_step: &str,
    progress: u8,
    error: Option<&str>,
    completed: bool,
) {
    // ... function body
}
```

### fn update_host_services

#### Definition

```rust
pub fn update_host_services(
    cloud_name: &str,
    host_name: &str,
    services: Vec<ServiceStatus>,
) {
    // ... function body
}
```

