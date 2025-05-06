# deployments (src/schemas/v1/api)

Path: `src/schemas/v1/api/deployments.rs`

## Table of Contents

* [struct Deployment](#struct-Deployment)
* [struct DeploymentRequest](#struct-DeploymentRequest)
* [struct ScaleRequest](#struct-ScaleRequest)
* [async fn list_deployments](#async-fn-list_deployments)

## Public Items

### struct Deployment

#### Definition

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

### struct DeploymentRequest

#### Definition

```rust
pub struct DeploymentRequest {
    name: String,
    memory: i64,
    instances: i64,
    org_id: i64,
}
```

### struct ScaleRequest

#### Definition

```rust
pub struct ScaleRequest {
    instances: i32,
    memory: i32,
}
```

### async fn list_deployments

#### Definition

```rust
pub async fn list_deployments(
    page: i64,
    per_page: i64,
    pool: &State<sqlx::MySqlPool>,
) -> Result<Json<Vec<Deployment>>, Status> {
    // ... function body
}
```

