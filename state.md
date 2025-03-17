# state (src)

Path: `src/state.rs`

## Table of Contents

* [struct SharedState](#sharedstate)
* [item node_id:](#node_id:)
* [item is_leader:](#is_leader:)
* [item cluster_size:](#cluster_size:)
* [item leader_id:](#leader_id:)
* [fn new](#new)

## Public Items

## All Public Items

### struct SharedState

```rust
pub struct SharedState {
    pub node_id: Arc<str>,
    pub is_leader: bool,
    pub cluster_size: usize,
    pub leader_id: Option<Arc<str>>,
}
```

### item node_id:

```rust
    pub node_id: Arc<str>,
    pub is_leader: bool,
    pub cluster_size: usize,
    pub leader_id: Option<Arc<str>>,
}

```

### item is_leader:

```rust
    pub is_leader: bool,
    pub cluster_size: usize,
    pub leader_id: Option<Arc<str>>,
}

impl SharedState {
    // ... implementation
}
```

### item cluster_size:

```rust
    pub cluster_size: usize,
    pub leader_id: Option<Arc<str>>,
}

impl SharedState {
    // ... implementation
}
```

### item leader_id:

```rust
    pub leader_id: Option<Arc<str>>,
}

impl SharedState {
    // ... implementation
}
```

### fn new

```rust
    pub fn new(node_id: Arc<str>) -> Self {
        Self {
    // ... implementation
}
```

