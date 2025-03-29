# bootstrap (src/api/v1/platforms/subroutes)

Path: `src/api/v1/platforms/subroutes/bootstrap.rs`

## Table of Contents

* [fn bootstrap_host](#fn-bootstrap_host)

## Public Items

### fn bootstrap_host

#### Definition

```rust
pub fn bootstrap_host(cloud_name: String, host_name: String) -> Json<ApiResponse> {
    let host_to_bootstrap = {
        let configs = GLOBAL_CONFIGS.read().unwrap();
        
        if let Some(config) = configs.get(&cloud_name) {
            config.ssh_hosts.iter().find(|h| h.name == host_name).cloned()
        } else {
            None
        }
    };

    if let Some(host) = host_to_bootstrap {
        // Spawn async task
        let cloud_name_clone = cloud_name.clone();
        let host_clone = host.clone();
        
        tokio::spawn(async move {
            simulate_host_bootstrap(cloud_name_clone, host_clone).await;
        });
        
        return Json(ApiResponse {
    // ... function body
}
```

