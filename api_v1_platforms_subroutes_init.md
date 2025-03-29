# init (src/api/v1/platforms/subroutes)

Path: `src/api/v1/platforms/subroutes/init.rs`

## Table of Contents

* [fn init_platform](#fn-init_platform)

## Public Items

### fn init_platform

#### Definition

```rust
pub fn init_platform(config: Json<CloudConfig>) -> Json<ApiResponse> {
    let cloud_name = config.cloud_name.clone();
    let config_data = config.into_inner();
    
    // Store the configuration in global state
    {
        let mut configs = GLOBAL_CONFIGS.write().unwrap();
        configs.insert(cloud_name.clone(), config_data.clone());
    }
    
    // Initialize deployment status for each host
    let mut host_statuses = Vec::new();
    for host in &config_data.ssh_hosts {
        host_statuses.push(HostDeploymentStatus {
            host: host.name.clone(),
            status: "pending".to_string(),
            services: Vec::new(),
            current_step: "Waiting to start".to_string(),
            progress: 0,
            error: None,
            completed: false,
    // ... function definition continues
    // ... function body
}
```

