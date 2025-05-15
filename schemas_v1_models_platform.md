# platform (src/schemas/v1/models)

Path: `src/schemas/v1/models/platform.rs`

## Table of Contents

* [struct Platform](#struct-Platform)

## Public Items

### struct Platform

#### Definition

```rust
pub struct Platform {
    pub id: Option<i64>,
    pub name: String,
    pub description: String,
    pub table_name: Option<String>,
    pub subdomain: Option<String>,
    pub created_at: Option<DateTime<Utc>>,
    pub updated_at: Option<DateTime<Utc>>,
    pub deleted_at: Option<DateTime<Utc>>,
```

