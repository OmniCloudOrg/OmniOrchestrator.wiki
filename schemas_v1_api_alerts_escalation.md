# escalation (src/schemas/v1/api/alerts)

Path: `src/schemas/v1/api/alerts/escalation.rs`

## Table of Contents

* [async fn get_alerts_needing_escalation](#async-fn-get_alerts_needing_escalation)

## Public Items

### async fn get_alerts_needing_escalation

#### Definition

```rust
pub async fn get_alerts_needing_escalation(
    platform_id: i64,
    org_id: Option<i64>,
    hours_threshold: Option<i64>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get alerts needing escalation

