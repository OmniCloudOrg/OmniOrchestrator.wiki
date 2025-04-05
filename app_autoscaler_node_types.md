# node_types (src/app_autoscaler)

Path: `src/app_autoscaler/node_types.rs`

## Table of Contents

* [enum NodeType](#enum-NodeType)
* [struct Node](#struct-Node)
* [fn new](#fn-new)
* [fn new_cloud](#fn-new_cloud)
* [fn has_capacity](#fn-has_capacity)
* [fn reserve_capacity](#fn-reserve_capacity)
* [fn release_capacity](#fn-release_capacity)
* [fn cpu_utilization](#fn-cpu_utilization)
* [fn memory_utilization](#fn-memory_utilization)
* [fn storage_utilization](#fn-storage_utilization)

## Public Items

### enum NodeType

#### Definition

```rust
pub enum NodeType {
    /// Physical server with capacity constraints
    Physical,
    /// Cloud provider (AWS, Azure, GCP) with "infinite" capacity
    Cloud,
    /// Edge node with limited resources
    Edge,
}
```

#### Documentation

Types of nodes that can host app instances

### struct Node

#### Definition

```rust
pub struct Node {
    /// Unique identifier for the node
    pub id: String,
    /// Human-readable name for the node
    pub name: String,
    /// Type of node (physical, cloud, etc.)
    pub node_type: NodeType,
    /// Total CPU cores available on this node
    pub total_cpu: u32,
    /// Total memory in MB available on this node
    pub total_memory: u32,
    /// Total storage in GB available on this node
    pub total_storage: u32,
    /// CPU cores currently allocated to app instances
    pub allocated_cpu: u32,
    /// Memory in MB currently allocated to app instances
    pub allocated_memory: u32,
    /// Storage in GB currently allocated to app instances
    pub allocated_storage: u32,
    /// Whether the node is online and available
    pub online: bool,
    /// The agent responsible for this node
    pub agent_id: String,
    /// Additional properties specific to this node
    pub properties: HashMap<String, String>,
}
```

#### Documentation

Represents a physical or cloud node that can host app instances

### fn new

#### Definition

```rust
    pub fn new(id: String, name: String, node_type: NodeType, agent_id: String, 
               total_cpu: u32, total_memory: u32, total_storage: u32) -> Self {
    // ... function body
}
```

#### Documentation

Create a new node with the specified capacity

### fn new_cloud

#### Definition

```rust
    pub fn new_cloud(id: String, name: String, agent_id: String) -> Self {
        Self {
    // ... function body
}
```

#### Documentation

Create a new cloud node with "infinite" capacity

### fn has_capacity

#### Definition

```rust
    pub fn has_capacity(&self, cpu: u32, memory: u32, storage: u32) -> bool {
        // Cloud nodes always have capacity
        if self.node_type == NodeType::Cloud {
    // ... function body
}
```

#### Documentation

Check if the node has enough capacity for the specified resources

### fn reserve_capacity

#### Definition

```rust
    pub fn reserve_capacity(&mut self, cpu: u32, memory: u32, storage: u32) -> Result<(), AutoscalerError> {
        if !self.has_capacity(cpu, memory, storage) {
    // ... function body
}
```

#### Documentation

Reserve capacity on this node

### fn release_capacity

#### Definition

```rust
    pub fn release_capacity(&mut self, cpu: u32, memory: u32, storage: u32) {
        self.allocated_cpu = self.allocated_cpu.saturating_sub(cpu);
```

#### Documentation

Release capacity on this node

### fn cpu_utilization

#### Definition

```rust
    pub fn cpu_utilization(&self) -> f32 {
        if self.total_cpu == 0 {
    // ... function body
}
```

#### Documentation

Get the percentage of CPU capacity in use

### fn memory_utilization

#### Definition

```rust
    pub fn memory_utilization(&self) -> f32 {
        if self.total_memory == 0 {
    // ... function body
}
```

#### Documentation

Get the percentage of memory capacity in use

### fn storage_utilization

#### Definition

```rust
    pub fn storage_utilization(&self) -> f32 {
        if self.total_storage == 0 {
    // ... function body
}
```

#### Documentation

Get the percentage of storage capacity in use

