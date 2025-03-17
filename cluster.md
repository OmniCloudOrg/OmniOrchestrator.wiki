# cluster (src)

Path: `src/cluster.rs`

## Table of Contents

* [struct NodeInfo](#nodeinfo)
* [item id:](#id:)
* [item port:](#port:)
* [item address:](#address:)
* [struct ClusterManager](#clustermanager)
* [item state:](#state:)
* [item nodes:](#nodes:)
* [fn new](#new)
* [async fn register_node](#register_node)
* [async fn remove_node](#remove_node)
* [async fn get_nodes](#get_nodes)
* [async fn get_nodes_and_self](#get_nodes_and_self)
* [async fn is_node_alive](#is_node_alive)

## Public Items

### item id:

Unique identifier for the node in the cluster

```rust
    pub id: Arc<str>,
    pub port: u16,
    pub address: Arc<str>,
}
```

### item port:

Port number the node is listening on

```rust
    pub port: u16,
    pub address: Arc<str>,
}

```

### item address:

Network address of the node

```rust
    pub address: Arc<str>,
}

```

### item state:

Shared state containing information about the current node and overall cluster

```rust
    pub state: Arc<RwLock<SharedState>>,
    pub nodes: Arc<RwLock<HashMap<Arc<str>, NodeInfo>>>,
}

impl ClusterManager {
    // ... implementation
}
```

### item nodes:

Thread-safe map of all nodes in the cluster, keyed by node address

```rust
    pub nodes: Arc<RwLock<HashMap<Arc<str>, NodeInfo>>>,
}

impl ClusterManager {
    // ... implementation
}
```

### fn new

Creates a new instance of the ClusterManager.Initializes a new cluster manager with the provided shared state andan empty nodes map. This is typically called during application startupto establish the cluster management subsystem.# Arguments* `state` - Shared state containing information about the current node# ReturnsA new ClusterManager instance ready to track and manage cluster nodes

```rust
    pub fn new(state: Arc<RwLock<SharedState>>) -> Self {
        Self {
    // ... implementation
}
```

### async fn register_node

Registers a new node in the cluster.This method adds a node to the cluster's node registry if it doesn't already exist.After registration, it updates the shared state with the new cluster size.The method uses colorized output to make debugging in the console easier.# Arguments* `node` - Information about the node to register# Side Effects* Updates the internal nodes map if the node is new* Updates the cluster size in the shared state* Prints diagnostic information to console

```rust
    pub async fn register_node(&self, node: NodeInfo) {
        let node_uid = node.address.clone();
```

### async fn remove_node

Removes a node from the cluster.This method removes a node from the cluster's node registry if it exists.After removal, it updates the shared state with the new cluster size.The method includes debug logging to track node removal operations.# Arguments* `node_uid` - Unique identifier of the node to remove, typically its address# Side Effects* Updates the internal nodes map by removing the specified node* Updates the cluster size in the shared state* Logs diagnostic information about the removal operation

```rust
    pub async fn remove_node(&self, node_uid: Arc<str>) {
        debug!(
            "{}{}",
    // ... implementation
}
```

### async fn get_nodes

Retrieves a list of all known nodes in the cluster.This method provides a snapshot of all the nodes currently registeredin the cluster manager. It's useful for operations that need to iterateover all nodes or display cluster status information.# ReturnsA vector containing information about all known nodes in the cluster

```rust
    pub async fn get_nodes(&self) -> Vec<NodeInfo> {
        let nodes = self.nodes.read().await;
```

### async fn get_nodes_and_self

Retrieves a list of all known nodes plus the current node.This method provides a complete view of the cluster including the current node.It's particularly useful for operations that need a complete picture of the cluster,such as leader election or quorum calculations.# ReturnsA vector containing information about all nodes in the cluster, including the current node# Side Effects* Prints diagnostic information about the current node and known nodes to console

```rust
    pub async fn get_nodes_and_self(&self) -> Vec<NodeInfo> {
        let state = self.state.read().await;
```

### async fn is_node_alive

Checks if a specific node is currently active in the cluster.This method determines if a node is still considered active within the clusterby checking if it exists in the nodes registry. It's useful for operations thatneed to verify a node's presence before attempting to communicate with it.# Arguments* `node_uid` - Unique identifier of the node to check, typically its address# Returns`true` if the node is active in the cluster, `false` otherwise

```rust
    pub async fn is_node_alive(&self, node_uid: Arc<str>) -> bool {
        let nodes = self.nodes.read().await;
```

## All Public Items

### struct NodeInfo

```rust
pub struct NodeInfo {
    pub id: Arc<str>,
    pub port: u16,
    pub address: Arc<str>,
}
```

### item id:

```rust
    pub id: Arc<str>,
    pub port: u16,
    pub address: Arc<str>,
}
```

### item port:

```rust
    pub port: u16,
    pub address: Arc<str>,
}

```

### item address:

```rust
    pub address: Arc<str>,
}

```

### struct ClusterManager

```rust
pub struct ClusterManager {
    pub state: Arc<RwLock<SharedState>>,
    pub nodes: Arc<RwLock<HashMap<Arc<str>, NodeInfo>>>,
}
```

### item state:

```rust
    pub state: Arc<RwLock<SharedState>>,
    pub nodes: Arc<RwLock<HashMap<Arc<str>, NodeInfo>>>,
}

impl ClusterManager {
    // ... implementation
}
```

### item nodes:

```rust
    pub nodes: Arc<RwLock<HashMap<Arc<str>, NodeInfo>>>,
}

impl ClusterManager {
    // ... implementation
}
```

### fn new

```rust
    pub fn new(state: Arc<RwLock<SharedState>>) -> Self {
        Self {
    // ... implementation
}
```

### async fn register_node

```rust
    pub async fn register_node(&self, node: NodeInfo) {
        let node_uid = node.address.clone();
```

### async fn remove_node

```rust
    pub async fn remove_node(&self, node_uid: Arc<str>) {
        debug!(
            "{}{}",
    // ... implementation
}
```

### async fn get_nodes

```rust
    pub async fn get_nodes(&self) -> Vec<NodeInfo> {
        let nodes = self.nodes.read().await;
```

### async fn get_nodes_and_self

```rust
    pub async fn get_nodes_and_self(&self) -> Vec<NodeInfo> {
        let state = self.state.read().await;
```

### async fn is_node_alive

```rust
    pub async fn is_node_alive(&self, node_uid: Arc<str>) -> bool {
        let nodes = self.nodes.read().await;
```

