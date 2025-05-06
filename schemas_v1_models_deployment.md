# deployment (src/schemas/v1/models)

Path: `src/schemas/v1/models/deployment.rs`

## Table of Contents

* [struct Deployment](#struct-Deployment)

## Public Items

### struct Deployment

#### Definition

```rust
pub struct Deployment {
    pub id: i64,
    pub status: String, // enum: 'pending', 'in_progress', 'deployed', 'failed'
    pub app_id: i64,
    pub build_id: i64,
    pub created_at: DateTime<Utc>,
    pub started_at: Option<DateTime<Utc>>,
    pub completed_at: Option<DateTime<Utc>>,
```

