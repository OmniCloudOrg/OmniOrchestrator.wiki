# deployments (src/api/v1)

Path: `src/api/v1/deployments.rs`

## Table of Contents

* [struct Deployment](#deployment)
* [struct DeploymentRequest](#deploymentrequest)
* [struct ScaleRequest](#scalerequest)
* [async fn list_deployments](#list_deployments)

## Public Items

### struct Deployment

```rust
pub struct Deployment {
    id: String,
    name: String,
    owner: String,
    instances: i64,
    memory: i64, // in MB
    status: String,
    created_at: chrono::DateTime<chrono::Utc>,
    updated_at: chrono::DateTime<chrono::Utc>,
}
```

#### Fields/Variants

* `id: String`
* `name: String`
* `owner: String`
* `instances: i64`
* `memory: i64`
* `status: String`
* `created_at: chrono::DateTime<chrono::Utc>`
* `updated_at: chrono::DateTime<chrono::Utc>`

### struct DeploymentRequest

```rust
pub struct DeploymentRequest {
    name: String,
    memory: i64,
    instances: i64,
    org_id: i64,
}
```

#### Fields/Variants

* `name: String`
* `memory: i64`
* `instances: i64`
* `org_id: i64`

### struct ScaleRequest

```rust
pub struct ScaleRequest {
    instances: i32,
    memory: i32,
}
```

#### Fields/Variants

* `instances: i32`
* `memory: i32`

### async fn list_deployments

```rust
pub async fn list_deployments(
    page: i64,
    per_page: i64,
    pool: &State<sqlx::MySqlPool>,
) -> Result<Json<Vec<Deployment>>, Status> {
    // ... implementation
}
```

