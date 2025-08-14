# types (src/schemas/v1/api/apps)

Path: `src/schemas/v1/api/apps/types.rs`

## Table of Contents

* [struct Application](#struct-Application)
* [struct ScaleRequest](#struct-ScaleRequest)
* [struct AppStats](#struct-AppStats)
* [struct CreateAppRequest](#struct-CreateAppRequest)
* [struct UpdateAppRequest](#struct-UpdateAppRequest)

## Public Items

### struct Application

#### Definition

```rust
pub struct Application {
    /// Unique identifier for the application
    pub id: String,
    /// Name of the application
    pub name: String,
    /// Owner of the application
    pub owner: String,
    /// Number of running instances
    pub instances: i64,
    /// Memory allocation in MB
    pub memory: i64,
    /// Current status of the application
    pub status: String,
    /// Creation timestamp
    pub created_at: chrono::DateTime<chrono::Utc>,
    /// Last update timestamp
    pub updated_at: chrono::DateTime<chrono::Utc>,
}
```

#### Documentation

Represents an application in the system.

### struct ScaleRequest

#### Definition

```rust
pub struct ScaleRequest {
    /// Number of instances to scale to
    pub instances: i32,
    /// Memory allocation in MB to scale to
    pub memory: i32,
}
```

#### Documentation

Request data for scaling an application.

### struct AppStats

#### Definition

```rust
pub struct AppStats {
    /// CPU usage as a percentage
    pub cpu_usage: f64,
    /// Memory usage in bytes
    pub memory_usage: i64,
    /// Disk usage in bytes
    pub disk_usage: i64,
    /// Average number of requests per second
    pub requests_per_second: f64,
    /// Average response time in milliseconds
    pub response_time_ms: i64,
}
```

#### Documentation

Statistics for an application's resource usage and performance.

### struct CreateAppRequest

#### Definition

```rust
pub struct CreateAppRequest {
    /// Name of the application
    pub name: String,
    /// Memory allocation in MB
    pub memory: i64,
    /// Number of instances
    pub instances: i64,
    /// Organization ID that owns the application
    pub org_id: i64,
}
```

#### Documentation

Request data for creating a new application.

### struct UpdateAppRequest

#### Definition

```rust
pub struct UpdateAppRequest {
    /// New name for the application
    pub name: String,
    /// New memory allocation in MB
    pub memory: i64,
    /// New number of instances
    pub instances: i64,
    /// Organization ID that owns the application
    pub org_id: i64,
```

#### Documentation

Request data for updating an existing application.

