# permission (src/schemas/v1/models)

Path: `src/schemas/v1/models/permission.rs`

## Table of Contents

* [struct Permission](#struct-Permission)

## Public Items

### struct Permission

#### Definition

```rust
pub struct Permission {
    pub id: i64,
    pub name: String,
    pub created_at: DateTime<Utc>,
    pub description: Option<String>,
    pub resource_type: Option<String>,
```

