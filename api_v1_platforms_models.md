# models (src/api/v1/platforms)

Path: `src/api/v1/platforms/models.rs`

## Table of Contents

* [struct SshHost](#struct-SshHost)
* [struct CloudConfig](#struct-CloudConfig)
* [struct ApiResponse](#struct-ApiResponse)
* [struct HostDeploymentStatus](#struct-HostDeploymentStatus)
* [struct ServiceStatus](#struct-ServiceStatus)

## Public Items

### struct SshHost

#### Definition

```rust
pub struct SshHost {
    pub name: String,
    pub hostname: String,
    pub username: String,
    pub port: u16,
    pub identity_file: Option<String>,
    pub is_bastion: bool,
}
```

### struct CloudConfig

#### Definition

```rust
pub struct CloudConfig {
    pub company_name: String,
    pub admin_name: String,
    pub cloud_name: String,
    pub region: String,
    pub ssh_hosts: Vec<SshHost>,
    pub enable_monitoring: bool,
    pub enable_backups: bool,
    pub backup_retention_days: u32,
}
```

### struct ApiResponse

#### Definition

```rust
pub struct ApiResponse {
    pub status: String,
    pub message: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub data: Option<Value>,
}
```

### struct HostDeploymentStatus

#### Definition

```rust
pub struct HostDeploymentStatus {
    pub host: String,
    pub status: String,
    pub services: Vec<ServiceStatus>,
    pub current_step: String,
    pub progress: u8,
    pub error: Option<String>,
    pub completed: bool,
}
```

### struct ServiceStatus

#### Definition

```rust
pub struct ServiceStatus {
    pub name: String,
    pub status: String,
    pub uptime: Option<String>,
    pub cpu: Option<String>,
    pub memory: Option<String>,
}
```

