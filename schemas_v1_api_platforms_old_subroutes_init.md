# init (src/schemas/v1/api/platforms_old/subroutes)

Path: `src/schemas/v1/api/platforms_old/subroutes/init.rs`

## Table of Contents

* [fn init_platform](#fn-init_platform)

## Public Items

### fn init_platform

#### Definition

```rust
pub fn init_platform(config: Json<CloudConfig>) -> Json<ApiResponse> {
    let cloud_name = config.cloud_name.clone();
```

