# tables (src/db/v1)

Path: `src/db/v1/tables.rs`

## Table of Contents

* [struct User](#user)
* [struct App](#app)
* [struct Org](#org)
* [struct Region](#region)
* [struct Role](#role)
* [struct Permission](#permission)
* [struct Build](#build)
* [struct Deployment](#deployment)
* [struct Instance](#instance)
* [struct AuditLog](#auditlog)

## Public Items

### struct User

```rust
pub struct User {
    pub id: i64,
    pub name: String,
    pub salt: String,
    pub email: String,
    pub active: bool,
    pub password: String,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
    pub last_login_at: Option<DateTime<Utc>>,
}
```

#### Fields/Variants

* `id: i64`
* `name: String`
* `salt: String`
* `email: String`
* `active: bool`
* `password: String`
* `created_at: DateTime<Utc>`
* `updated_at: DateTime<Utc>`
* `last_login_at: Option<DateTime<Utc>>`

### struct App

```rust
pub struct App {
    pub id: i64,
    pub name: String,
    pub org_id: i64,
    pub git_repo: Option<String>,
    pub region_id: Option<i64>,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
    pub git_branch: Option<String>,
    pub maintenance_mode: bool,
    pub container_image_url: Option<String>,
}
```

#### Fields/Variants

* `id: i64`
* `name: String`
* `org_id: i64`
* `git_repo: Option<String>`
* `region_id: Option<i64>`
* `created_at: DateTime<Utc>`
* `updated_at: DateTime<Utc>`
* `git_branch: Option<String>`
* `maintenance_mode: bool`
* `container_image_url: Option<String>`

### struct Org

```rust
pub struct Org {
    pub id: i64,
    pub name: String,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}
```

#### Fields/Variants

* `id: i64`
* `name: String`
* `created_at: DateTime<Utc>`
* `updated_at: DateTime<Utc>`

### struct Region

```rust
pub struct Region {
    pub id: i64,
    pub name: String,
    pub provider: String, // enum in DB: 'kubernetes' or 'custom'
    pub status: String,   // enum in DB: 'active', 'maintenance', 'offline'
    pub created_at: DateTime<Utc>,
}
```

#### Fields/Variants

* `id: i64`
* `name: String`
* `provider: String`
* `status: String`
* `created_at: DateTime<Utc>`

### struct Role

```rust
pub struct Role {
    pub id: i64,
    pub name: String,
    pub created_at: DateTime<Utc>,
    pub description: Option<String>,
}
```

#### Fields/Variants

* `id: i64`
* `name: String`
* `created_at: DateTime<Utc>`
* `description: Option<String>`

### struct Permission

```rust
pub struct Permission {
    pub id: i64,
    pub name: String,
    pub created_at: DateTime<Utc>,
    pub description: Option<String>,
    pub resource_type: Option<String>,
}
```

#### Fields/Variants

* `id: i64`
* `name: String`
* `created_at: DateTime<Utc>`
* `description: Option<String>`
* `resource_type: Option<String>`

### struct Build

```rust
pub struct Build {
    pub id: i64,
    pub app_id: i64,
    pub source_version: Option<String>,
    pub commit_sha: Option<String>,
    pub commit_message: Option<String>,
    pub author: Option<String>,
    pub status: String, // enum: 'pending', 'building', 'succeeded', 'failed', 'canceled'
    pub build_pack_used: Option<String>,
    pub build_pack_url: Option<String>,
    pub build_pack_version: Option<String>,
    pub build_image: Option<String>,
    pub build_arguments: Option<serde_json::Value>,
    pub build_environment: Option<serde_json::Value>,
    pub build_cache_key: Option<String>,
    pub log_url: Option<String>,
    pub artifact_url: Option<String>,
    pub artifact_checksum: Option<String>,
    pub artifact_size: Option<i64>,
    pub error_message: Option<String>,
    pub started_at: Option<DateTime<Utc>>,
    // ... additional fields/variants
}
```

#### Fields/Variants

* `id: i64`
* `app_id: i64`
* `source_version: Option<String>`
* `commit_sha: Option<String>`
* `commit_message: Option<String>`
* `author: Option<String>`
* `status: String`
* `build_pack_used: Option<String>`
* `build_pack_url: Option<String>`
* `build_pack_version: Option<String>`
* `build_image: Option<String>`
* `build_arguments: Option<serde_json::Value>`
* `build_environment: Option<serde_json::Value>`
* `build_cache_key: Option<String>`
* `log_url: Option<String>`
* `artifact_url: Option<String>`
* `artifact_checksum: Option<String>`
* `artifact_size: Option<i64>`
* `error_message: Option<String>`
* `started_at: Option<DateTime<Utc>>`
* `completed_at: Option<DateTime<Utc>>`
* `build_duration: Option<i32>`
* `created_at: DateTime<Utc>`

### struct Deployment

```rust
pub struct Deployment {
    pub id: i64,
    pub status: String, // enum: 'pending', 'in_progress', 'deployed', 'failed'
    pub app_id: i64,
    pub build_id: i64,
    pub created_at: DateTime<Utc>,
    pub started_at: Option<DateTime<Utc>>,
    pub completed_at: Option<DateTime<Utc>>,
}
```

#### Fields/Variants

* `id: i64`
* `status: String`
* `app_id: i64`
* `build_id: i64`
* `created_at: DateTime<Utc>`
* `started_at: Option<DateTime<Utc>>`
* `completed_at: Option<DateTime<Utc>>`

### struct Instance

```rust
pub struct Instance {
    pub id: i64,
    pub app_id: i64,
    pub instance_type: String,
    pub guid: String,
    pub status: String, // enum: 'running', 'starting', 'stopping', 'stopped', 'crashed', 'terminated', 'unknown'
    pub container_id: Option<String>,
    pub container_ip: Option<String>,
    pub allocation_id: Option<i64>,
    pub node_id: Option<i64>,
    pub instance_index: i32,
    pub last_health_check: Option<DateTime<Utc>>,
    pub health_status: String, // enum: 'healthy', 'unhealthy', 'unknown'
    pub cpu_usage: Option<f64>,
    pub memory_usage: Option<f64>,
    pub disk_usage: Option<f64>,
    pub uptime: Option<i32>,
    pub restart_count: Option<i32>,
    pub last_restart_reason: Option<String>,
    pub start_time: Option<DateTime<Utc>>,
    pub stop_time: Option<DateTime<Utc>>,
    // ... additional fields/variants
}
```

#### Fields/Variants

* `id: i64`
* `app_id: i64`
* `instance_type: String`
* `guid: String`
* `status: String`
* `container_id: Option<String>`
* `container_ip: Option<String>`
* `allocation_id: Option<i64>`
* `node_id: Option<i64>`
* `instance_index: i32`
* `last_health_check: Option<DateTime<Utc>>`
* `health_status: String`
* `cpu_usage: Option<f64>`
* `memory_usage: Option<f64>`
* `disk_usage: Option<f64>`
* `uptime: Option<i32>`
* `restart_count: Option<i32>`
* `last_restart_reason: Option<String>`
* `start_time: Option<DateTime<Utc>>`
* `stop_time: Option<DateTime<Utc>>`
* `exit_code: Option<i32>`
* `exit_reason: Option<String>`
* `scheduler_metadata: Option<serde_json::Value>`
* `created_at: DateTime<Utc>`
* `updated_at: DateTime<Utc>`

### struct AuditLog

```rust
pub struct AuditLog {
    pub id: i64,
    pub org_id: Option<i64>,
    pub action: String,
    pub user_id: Option<i64>,
    pub created_at: DateTime<Utc>,
    pub resource_id: Option<String>,
    pub resource_type: String,
}
```

#### Fields/Variants

* `id: i64`
* `org_id: Option<i64>`
* `action: String`
* `user_id: Option<i64>`
* `created_at: DateTime<Utc>`
* `resource_id: Option<String>`
* `resource_type: String`

