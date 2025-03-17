# deployments (src/api/v1)

Path: `src/api/v1/deployments.rs`

## Public Items

* `pub struct Deployment `
* `pub struct DeploymentRequest `
* `pub struct ScaleRequest `
* `pub async fn list_deployments`

## Public API Reference

### struct Deployment {
    id: String,
    name: Stri...

```rust
pub struct Deployment { ... }
```

### struct DeploymentRequest {
    name: String,
    m...

```rust
pub struct DeploymentRequest { ... }
```

### struct ScaleRequest {
    instances: i32,
    memo...

```rust
pub struct ScaleRequest { ... }
```

### pub async fn list_deployments(

```rust
pub async fn list_deployments(
```

