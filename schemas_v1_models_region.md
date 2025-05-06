# region (src/schemas/v1/models)

Path: `src/schemas/v1/models/region.rs`

## Table of Contents

* [struct Region](#struct-Region)

## Public Items

### struct Region

#### Definition

```rust
pub struct Region {
    pub id: i64,
    pub name: String,
    pub provider: i64, // enum in DB: 'kubernetes' or 'custom'
    pub created_at: DateTime<Utc>,
}
```

