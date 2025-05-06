# metrics (src/schemas/v1/models)

Path: `src/schemas/v1/models/metrics.rs`

## Table of Contents

* [struct Metric](#struct-Metric)

## Public Items

### struct Metric

#### Definition

```rust
pub struct Metric {
    pub id: i64,
    pub app_id: Option<i64>,
    pub metric_name: String,
    pub metric_value: f64,
    pub labels: Option<Value>,
    pub timestamp: Option<NaiveDateTime>,
```

