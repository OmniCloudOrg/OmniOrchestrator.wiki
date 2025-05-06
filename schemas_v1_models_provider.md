# provider (src/schemas/v1/models)

Path: `src/schemas/v1/models/provider.rs`

## Table of Contents

* [struct Provider](#struct-Provider)
* [struct ProviderAuditLog](#struct-ProviderAuditLog)
* [struct ProviderRegion](#struct-ProviderRegion)

## Public Items

### struct Provider

#### Definition

```rust
pub struct Provider {
    pub id: i64,
    pub name: String,
    pub display_name: String,
    pub provider_type: String, // enum in DB: 'kubernetes' or 'custom'
    pub status: String, // enum in DB: 'active', 'inactive', 'maintenance'
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}
```

### struct ProviderAuditLog

#### Definition

```rust
pub struct ProviderAuditLog {
    pub id: i64,
    pub provider_id: i64,
    pub action: String,
    pub details: Option<String>,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}
```

### struct ProviderRegion

#### Definition

```rust
pub struct ProviderRegion {
    #[sqlx(flatten)]
    region: Region,
    provider_name: String,
    binding_status: String,
}
```

#### Documentation

List provider-regions.  This function fetches all regions from the database, paired with their providers and their binding table data.

