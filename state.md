# state (src)

Path: `src/state.rs`

## Table of Contents

* [struct SharedState](#sharedstate)
* [fn new](#new)

## Public Items

### struct SharedState

```rust
pub struct SharedState {
    pub node_id: Arc<str>,
    pub is_leader: bool,
    pub cluster_size: usize,
    pub leader_id: Option<Arc<str>>,
}
```

#### Fields/Variants

* `node_id: Arc<str>`
* `is_leader: bool`
* `cluster_size: usize`
* `leader_id: Option<Arc<str>>`

### fn new

```rust
    pub fn new(node_id: Arc<str>) -> Self {
    // ... implementation
}
```

