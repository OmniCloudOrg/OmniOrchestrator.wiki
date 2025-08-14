# types (src/schemas/v1/api/alerts)

Path: `src/schemas/v1/api/alerts/types.rs`

## Table of Contents

* [struct CreateAlertRequest](#struct-CreateAlertRequest)
* [struct UpdateAlertStatusRequest](#struct-UpdateAlertStatusRequest)
* [struct AcknowledgeAlertRequest](#struct-AcknowledgeAlertRequest)
* [struct CreateEscalationRequest](#struct-CreateEscalationRequest)
* [struct BulkUpdateStatusRequest](#struct-BulkUpdateStatusRequest)

## Public Items

### struct CreateAlertRequest

#### Definition

```rust
pub struct CreateAlertRequest {
    pub alert_type: String,
    pub severity: String,
    pub service: String,
    pub message: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub metadata: Option<serde_json::Value>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub org_id: Option<i64>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub app_id: Option<i64>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub instance_id: Option<i64>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub region_id: Option<i64>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub node_id: Option<i64>,
}
```

### struct UpdateAlertStatusRequest

#### Definition

```rust
pub struct UpdateAlertStatusRequest {
    pub status: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub notes: Option<String>,
}
```

### struct AcknowledgeAlertRequest

#### Definition

```rust
pub struct AcknowledgeAlertRequest {
    #[serde(skip_serializing_if = "Option::is_none")]
    pub notes: Option<String>,
    #[serde(default)]
    pub update_status: bool,
}
```

### struct CreateEscalationRequest

#### Definition

```rust
pub struct CreateEscalationRequest {
    pub escalation_level: i64,
    pub escalated_to: serde_json::Value,
    pub escalation_method: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub response_required_by: Option<DateTime<Utc>>,
}
```

### struct BulkUpdateStatusRequest

#### Definition

```rust
pub struct BulkUpdateStatusRequest {
    #[serde(skip_serializing_if = "Option::is_none")]
    pub ids: Option<Vec<i64>>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub service: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub app_id: Option<i64>,
    pub status: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub notes: Option<String>,
```

