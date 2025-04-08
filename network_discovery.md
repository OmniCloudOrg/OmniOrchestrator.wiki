# discovery (src/network)

Path: `src/network/discovery.rs`

## Table of Contents

* [enum NodeType](#enum-NodeType)
* [struct EnvironmentNode](#struct-EnvironmentNode)
* [fn new](#fn-new)
* [fn with_details](#fn-with_details)
* [fn is_online](#fn-is_online)
* [fn to_json](#fn-to_json)

## Public Items

### enum NodeType

#### Definition

```rust
pub enum NodeType {
    /// Master control node that manages system-wide operations
    Master,
    
    /// Director node that manages virtualization and resources
    Director,
    
    /// Orchestrator node that handles application scheduling
    Orchestrator,
    
    /// Network controller node that manages connectivity
    NetworkController,
    
    /// Application catalog node that stores application definitions
    ApplicationCatalog,
    
    /// Storage node that provides persistent storage for volumes
    Storage,
    
    /// Compute node that runs application workloads
    Compute,
    
    /// Edge node that handles edge computing workloads
    Edge,
    
    /// Gateway node that handles external connectivity
    Gateway,
    
    /// Unknown node type
    Unknown,
}
```

#### Documentation

Types of nodes in an OmniCloud environment

### struct EnvironmentNode

#### Definition

```rust
pub struct EnvironmentNode {
    /// Unique identifier for the node
    pub id: String,
    
    /// Human-readable name of the node
    pub name: String,
    
    /// Type of node
    pub node_type: NodeType,
    
    /// IP address of the node
    pub ip_address: String,
    
    /// Hostname of the node
    pub hostname: String,
    
    /// Status of the node (e.g., "online", "offline", "maintenance")
    pub status: String,
    
    /// Additional metadata about the node
    pub metadata: Option<serde_json::Value>,
}
```

#### Documentation

Represents a node in an OmniCloud environment

### fn new

#### Definition

```rust
    pub fn new(node_type: NodeType) -> Self {
        Self {
    // ... function body
}
```

#### Documentation

Create a new EnvironmentNode with default values

### fn with_details

#### Definition

```rust
    pub fn with_details(
        name: impl Into<String>,
        node_type: NodeType,
        ip_address: impl Into<String>,
        hostname: impl Into<String>,
        status: impl Into<String>,
    ) -> Self {
    // ... function body
}
```

#### Documentation

Create a new EnvironmentNode with specified values

### fn is_online

#### Definition

```rust
    pub fn is_online(&self) -> bool {
        self.status == "online"
    }
    
    /// Convert the node into a JSON value
    pub fn to_json(&self) -> serde_json::Value {
    // ... function body
}
```

#### Documentation

Check if the node is online

### fn to_json

#### Definition

```rust
    pub fn to_json(&self) -> serde_json::Value {
        serde_json::to_value(self).unwrap_or(serde_json::Value::Null)
    }
    // ... function body
}
```

#### Documentation

Convert the node into a JSON value

