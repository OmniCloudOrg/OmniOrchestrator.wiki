# audit_log (src/schemas/v1/models)

Path: `src/schemas/v1/models/audit_log.rs`

## Table of Contents

* [struct ProviderAuditLog](#struct-ProviderAuditLog)
* [struct AuditLog](#struct-AuditLog)

## Public Items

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

### struct AuditLog

#### Definition

```rust
pub struct AuditLog {
    pub id: i64,
    pub org_id: Option<i64>,
    pub action: String,
    pub user_id: Option<i64>,
    pub created_at: DateTime<Utc>,
    pub resource_id: Option<String>,
    pub resource_type: String,
```

