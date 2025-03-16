# cluster

Path: `src/cluster.rs`

## Table of Contents

* [struct NodeInfo ](#struct-NodeInfo-)
* [struct ClusterManager ](#struct-ClusterManager-)

# Public Items

## struct NodeInfo 

```rust
pub struct NodeInfo {
```

Represents a node in the OmniOrchestrator cluster.

This structure contains all the necessary information to identify and
communicate with a specific node in the distributed system. Each node
is uniquely identified by its ID, and contains network location information.

# Fields

* `id` - Unique identifier for the node, typically in the format of "address:port"
* `port` - The port number that the node is listening on
* `address` - The network address of the node for communication

Represents a node in the OmniOrchestrator cluster.

This structure contains all the necessary information to identify and
communicate with a specific node in the distributed system. Each node
is uniquely identified by its ID, and contains network location information.

# Fields

* `id` - Unique identifier for the node, typically in the format of "address:port"
* `port` - The port number that the node is listening on
* `address` - The network address of the node for communication

## struct ClusterManager 

```rust
pub struct ClusterManager {
```

Represents a node in the OmniOrchestrator cluster.

This structure contains all the necessary information to identify and
communicate with a specific node in the distributed system. Each node
is uniquely identified by its ID, and contains network location information.

# Fields

* `id` - Unique identifier for the node, typically in the format of "address:port"
* `port` - The port number that the node is listening on
* `address` - The network address of the node for communication
    Unique identifier for the node in the cluster
    Port number the node is listening on
    Network address of the node
Central manager for cluster operations and node tracking.

The ClusterManager is responsible for maintaining the state of the entire 
cluster, including tracking which nodes are currently active, managing node
registration and removal, and providing information about the cluster's 
current composition.

It uses thread-safe data structures to allow concurrent access from multiple 
parts of the application, particularly important in a distributed system where
node changes can happen at any time.

# Fields

* `state` - Shared state that includes information about the current node and cluster
* `nodes` - Thread-safe map of all known nodes in the cluster, indexed by their address

Represents a node in the OmniOrchestrator cluster.

This structure contains all the necessary information to identify and
communicate with a specific node in the distributed system. Each node
is uniquely identified by its ID, and contains network location information.

# Fields

* `id` - Unique identifier for the node, typically in the format of "address:port"
* `port` - The port number that the node is listening on
* `address` - The network address of the node for communication
    Unique identifier for the node in the cluster
    Port number the node is listening on
    Network address of the node
Central manager for cluster operations and node tracking.

The ClusterManager is responsible for maintaining the state of the entire 
cluster, including tracking which nodes are currently active, managing node
registration and removal, and providing information about the cluster's 
current composition.

It uses thread-safe data structures to allow concurrent access from multiple 
parts of the application, particularly important in a distributed system where
node changes can happen at any time.

# Fields

* `state` - Shared state that includes information about the current node and cluster
* `nodes` - Thread-safe map of all known nodes in the cluster, indexed by their address

