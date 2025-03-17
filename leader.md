# leader (src)

Path: `src/leader.rs`

## Table of Contents

* [struct LeaderElection](#leaderelection)
* [fn new](#new)
* [async fn start](#start)

## Public Items

### struct LeaderElection

Manages leader election in the OmniOrchestrator cluster.The LeaderElection module is responsible for determining which node in the clustershould act as the leader. It implements a simple deterministic leader electionalgorithm based on node IDs to ensure that exactly one node assumes the leader role.Leader election is a critical component in distributed systems that ensures:- Coordination responsibilities are clearly assigned- A single point of truth exists for cluster-wide decisions- System stability is maintained through consistent leadershipThe election process runs periodically to accommodate cluster changes such asnodes joining or leaving the system.

```rust
pub struct LeaderElection {
    node_id: Arc<str>,
    
    state: Arc<RwLock<SharedState>>,
    
    #[allow(unused)]
    last_heartbeat: Arc<RwLock<std::time::Instant>>,
}
```

### fn new

Creates a new LeaderElection instance.Initializes the leader election module with the current node's identityand a reference to the shared state. The last_heartbeat is initialized tothe current time.# Arguments* `node_id` - Unique identifier for the current node* `state` - Shared state for tracking leadership status# ReturnsA new LeaderElection instance ready to begin the election process

```rust
    pub fn new(node_id: Arc<str>, state: Arc<RwLock<SharedState>>) -> Self {
        Self {
    // ... implementation
}
```

### async fn start

Starts the leader election process.This method begins a continuous cycle of leader elections at a fixed interval.Once started, it will periodically execute the election_cycle method todetermine the current leader based on the existing cluster composition.The election happens every 5 seconds, which provides a balance betweenresponsiveness to cluster changes and system overhead.# NoteThis method runs indefinitely in a loop and should typically bespawned in its own task or thread.

```rust
    pub async fn start(&self) {
        // Create a timer that ticks every 5 seconds
        let mut interval = time::interval(Duration::from_secs(5));
```

## All Public Items

### struct LeaderElection

```rust
pub struct LeaderElection {
    node_id: Arc<str>,
    
    state: Arc<RwLock<SharedState>>,
    
    #[allow(unused)]
    last_heartbeat: Arc<RwLock<std::time::Instant>>,
}
```

### fn new

```rust
    pub fn new(node_id: Arc<str>, state: Arc<RwLock<SharedState>>) -> Self {
        Self {
    // ... implementation
}
```

### async fn start

```rust
    pub async fn start(&self) {
        // Create a timer that ticks every 5 seconds
        let mut interval = time::interval(Duration::from_secs(5));
```

