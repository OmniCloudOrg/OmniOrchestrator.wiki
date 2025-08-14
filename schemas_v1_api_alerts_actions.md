# actions (src/schemas/v1/api/alerts)

Path: `src/schemas/v1/api/alerts/actions.rs`

## Table of Contents

* [async fn acknowledge_alert](#async-fn-acknowledge_alert)
* [async fn resolve_alert](#async-fn-resolve_alert)
* [async fn escalate_alert](#async-fn-escalate_alert)

## Public Items

### async fn acknowledge_alert

#### Definition

```rust
pub async fn acknowledge_alert(
    platform_id: i64,
    id: i64,
    ack_data: Json<AcknowledgeAlertRequest>,
    user: User, // Extract user from request guard
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Acknowledge an alert

### async fn resolve_alert

#### Definition

```rust
pub async fn resolve_alert(
    platform_id: i64,
    id: i64,
    resolve_data: Option<Json<HashMap<String, String>>>,
    user: User, // Extract user from request guard
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Resolve an alert

### async fn escalate_alert

#### Definition

```rust
pub async fn escalate_alert(
    platform_id: i64,
    id: i64,
    escalation_data: Json<CreateEscalationRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Create an escalation for an alert

