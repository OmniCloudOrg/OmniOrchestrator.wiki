# mod (src/worker_autoscaler)

Path: `src/worker_autoscaler/mod.rs`

## Table of Contents

* [enum AutoscalerError](#enum-AutoscalerError)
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
* [struct VM](#struct-VM)
* [fn serialize](#fn-serialize)
* [fn deserialize](#fn-deserialize)
* [fn new](#fn-new)
* [enum VMState](#enum-VMState)
* [trait Director](#trait-Director)
* [struct CloudDirector](#struct-CloudDirector)
* [fn new](#fn-new)
* [enum MetricThreshold](#enum-MetricThreshold)
* [enum ScalingAction](#enum-ScalingAction)
* [struct ScalingPolicy](#struct-ScalingPolicy)
* [struct WorkerAutoscaler](#struct-WorkerAutoscaler)
* [struct VMConfig](#struct-VMConfig)
* [struct VMTemplate](#struct-VMTemplate)
* [trait MetricsCollector](#trait-MetricsCollector)
* [fn new](#fn-new)
* [fn add_director](#fn-add_director)
* [fn set_metrics_collector](#fn-set_metrics_collector)
* [fn set_vm_template](#fn-set_vm_template)
* [fn set_preferred_node_type](#fn-set_preferred_node_type)
* [async fn discover_nodes](#async-fn-discover_nodes)
* [async fn discover_vms](#async-fn-discover_vms)
* [async fn scale_up](#async-fn-scale_up)
* [async fn scale_down](#async-fn-scale_down)
* [fn get_scaling_history](#fn-get_scaling_history)
* [fn get_scaling_stats](#fn-get_scaling_stats)
* [fn check_scaling](#fn-check_scaling)
* [fn create_default_cpu_memory_scaling_policy](#fn-create_default_cpu_memory_scaling_policy)

## Public Items

### enum AutoscalerError

#### Definition

```rust
pub enum AutoscalerError {
    #[error("Invalid metric value: {0}")]
    InvalidMetricValue(String),
    
    #[error("Failed to apply scaling decision: {0}")]
    ScalingFailed(String),
    
    #[error("Metric not found: {0}")]
    MetricNotFound(String),
    
    #[error("Insufficient node capacity: {0}")]
    InsufficientCapacity(String),
    
    #[error("Director communication failed: {0}")]
    DirectorError(String),
    
    #[error("Node not found: {0}")]
    NodeNotFound(String),
    
    #[error("VM not found: {0}")]
    VMNotFound(String),
}
```

#### Documentation

Errors that can occur during autoscaling operations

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

Types of nodes that can host VMs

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
    /// CPU cores currently allocated to VMs
    pub allocated_cpu: u32,
    /// Memory in MB currently allocated to VMs
    pub allocated_memory: u32,
    /// Storage in GB currently allocated to VMs
    pub allocated_storage: u32,
    /// Whether the node is online and available
    pub online: bool,
    /// The director responsible for this node
    pub director_id: String,
    /// Additional properties specific to this node
    pub properties: HashMap<String, String>,
}
```

#### Documentation

Represents a physical or cloud node that can host VMs

### fn new

#### Definition

```rust
    pub fn new(id: String, name: String, node_type: NodeType, director_id: String, 
               total_cpu: u32, total_memory: u32, total_storage: u32) -> Self {
        Self {
            id,
            name,
            node_type,
            total_cpu,
            total_memory,
            total_storage,
            allocated_cpu: 0,
            allocated_memory: 0,
            allocated_storage: 0,
            online: true,
            director_id,
            properties: HashMap::new(),
        }
    }
    
    /// Create a new cloud node with "infinite" capacity
    pub fn new_cloud(id: String, name: String, director_id: String) -> Self {
        Self {
    // ... function body
}
```

#### Documentation

Create a new node with the specified capacity

### fn new_cloud

#### Definition

```rust
    pub fn new_cloud(id: String, name: String, director_id: String) -> Self {
        Self {
            id,
            name,
            node_type: NodeType::Cloud,
            // High values to represent "infinite" capacity
            total_cpu: u32::MAX / 2,
            total_memory: u32::MAX / 2,
            total_storage: u32::MAX / 2,
            allocated_cpu: 0,
            allocated_memory: 0,
            allocated_storage: 0,
            online: true,
            director_id,
            properties: HashMap::new(),
        }
    }
    
    /// Check if the node has enough capacity for the specified resources
    pub fn has_capacity(&self, cpu: u32, memory: u32, storage: u32) -> bool {
        // Cloud nodes always have capacity
    // ... function definition continues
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
            return true;
        }
        
        self.allocated_cpu + cpu <= self.total_cpu &&
        self.allocated_memory + memory <= self.total_memory &&
        self.allocated_storage + storage <= self.total_storage
    }
    
    /// Reserve capacity on this node
    pub fn reserve_capacity(&mut self, cpu: u32, memory: u32, storage: u32) -> Result<(), AutoscalerError> {
        if !self.has_capacity(cpu, memory, storage) {
            return Err(AutoscalerError::InsufficientCapacity(format!(
                "Node {} does not have enough capacity for CPU:{}, Memory:{}MB, Storage:{}GB",
                self.id, cpu, memory, storage
            )));
        }
        
        self.allocated_cpu += cpu;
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
            return Err(AutoscalerError::InsufficientCapacity(format!(
                "Node {} does not have enough capacity for CPU:{}, Memory:{}MB, Storage:{}GB",
                self.id, cpu, memory, storage
            )));
        }
        
        self.allocated_cpu += cpu;
        self.allocated_memory += memory;
        self.allocated_storage += storage;
        
        Ok(())
    }
    
    /// Release capacity on this node
    pub fn release_capacity(&mut self, cpu: u32, memory: u32, storage: u32) {
        self.allocated_cpu = self.allocated_cpu.saturating_sub(cpu);
        self.allocated_memory = self.allocated_memory.saturating_sub(memory);
        self.allocated_storage = self.allocated_storage.saturating_sub(storage);
    }
    // ... function definition continues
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
        self.allocated_memory = self.allocated_memory.saturating_sub(memory);
        self.allocated_storage = self.allocated_storage.saturating_sub(storage);
    }
    
    /// Get the percentage of CPU capacity in use
    pub fn cpu_utilization(&self) -> f32 {
        if self.total_cpu == 0 {
            return 0.0;
        }
        (self.allocated_cpu as f32 / self.total_cpu as f32) * 100.0
    }
    
    /// Get the percentage of memory capacity in use
    pub fn memory_utilization(&self) -> f32 {
        if self.total_memory == 0 {
            return 0.0;
        }
        (self.allocated_memory as f32 / self.total_memory as f32) * 100.0
    }
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Release capacity on this node

### fn cpu_utilization

#### Definition

```rust
    pub fn cpu_utilization(&self) -> f32 {
        if self.total_cpu == 0 {
            return 0.0;
        }
        (self.allocated_cpu as f32 / self.total_cpu as f32) * 100.0
    }
    
    /// Get the percentage of memory capacity in use
    pub fn memory_utilization(&self) -> f32 {
        if self.total_memory == 0 {
            return 0.0;
        }
        (self.allocated_memory as f32 / self.total_memory as f32) * 100.0
    }
    
    /// Get the percentage of storage capacity in use
    pub fn storage_utilization(&self) -> f32 {
        if self.total_storage == 0 {
            return 0.0;
        }
        (self.allocated_storage as f32 / self.total_storage as f32) * 100.0
    // ... function definition continues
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
            return 0.0;
        }
        (self.allocated_memory as f32 / self.total_memory as f32) * 100.0
    }
    
    /// Get the percentage of storage capacity in use
    pub fn storage_utilization(&self) -> f32 {
        if self.total_storage == 0 {
            return 0.0;
        }
        (self.allocated_storage as f32 / self.total_storage as f32) * 100.0
    }
}

/// Represents a VM managed by the autoscaler
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct VM {
    /// Unique identifier for the VM
    pub id: String,
    // ... function definition continues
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
            return 0.0;
        }
        (self.allocated_storage as f32 / self.total_storage as f32) * 100.0
    }
}

/// Represents a VM managed by the autoscaler
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct VM {
    /// Unique identifier for the VM
    pub id: String,
    /// Human-readable name for the VM
    pub name: String,
    /// ID of the node hosting this VM
    pub node_id: String,
    /// CPU cores allocated to this VM
    pub cpu: u32,
    /// Memory in MB allocated to this VM
    pub memory: u32,
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Get the percentage of storage capacity in use

### struct VM

#### Definition

```rust
pub struct VM {
    /// Unique identifier for the VM
    pub id: String,
    /// Human-readable name for the VM
    pub name: String,
    /// ID of the node hosting this VM
    pub node_id: String,
    /// CPU cores allocated to this VM
    pub cpu: u32,
    /// Memory in MB allocated to this VM
    pub memory: u32,
    /// Storage in GB allocated to this VM
    pub storage: u32,
    /// Current state of the VM
    pub state: VMState,
    /// When the VM was created (as milliseconds since UNIX epoch)
    #[serde(with = "timestamp_serde")]
    pub created_at: Instant,
    /// Last time the VM state was updated (as milliseconds since UNIX epoch)
    #[serde(with = "timestamp_serde")]
    pub updated_at: Instant,
    /// Additional properties specific to this VM
    pub properties: HashMap<String, String>,
}
```

#### Documentation

Represents a VM managed by the autoscaler

### fn serialize

#### Definition

```rust
    pub fn serialize<S>(instant: &Instant, serializer: S) -> Result<S::Ok, S::Error>
    where
        S: Serializer,
    {
        let duration = instant.duration_since(Instant::now()) + SystemTime::now()
            .duration_since(UNIX_EPOCH)
            .unwrap_or(Duration::from_secs(0));
        serializer.serialize_u64(duration.as_millis() as u64)
    }

    pub fn deserialize<'de, D>(deserializer: D) -> Result<Instant, D::Error>
    where
        D: Deserializer<'de>,
    {
        let millis = u64::deserialize(deserializer)?;
        let duration = Duration::from_millis(millis);
        let system_now = SystemTime::now()
            .duration_since(UNIX_EPOCH)
            .unwrap_or(Duration::from_secs(0));
        Ok(Instant::now() - (system_now - duration))
    }
    // ... function definition continues
    // ... function body
}
```

### fn deserialize

#### Definition

```rust
    pub fn deserialize<'de, D>(deserializer: D) -> Result<Instant, D::Error>
    where
        D: Deserializer<'de>,
    {
        let millis = u64::deserialize(deserializer)?;
        let duration = Duration::from_millis(millis);
        let system_now = SystemTime::now()
            .duration_since(UNIX_EPOCH)
            .unwrap_or(Duration::from_secs(0));
        Ok(Instant::now() - (system_now - duration))
    }
}

impl VM {
    /// Create a new VM
    pub fn new(id: String, name: String, node_id: String, cpu: u32, memory: u32, storage: u32) -> Self {
        let now = Instant::now();
        Self {
            id,
            name,
            node_id,
    // ... function definition continues
    // ... function body
}
```

### fn new

#### Definition

```rust
    pub fn new(id: String, name: String, node_id: String, cpu: u32, memory: u32, storage: u32) -> Self {
        let now = Instant::now();
        Self {
            id,
            name,
            node_id,
            cpu,
            memory,
            storage,
            state: VMState::Creating,
            created_at: now,
            updated_at: now,
            properties: HashMap::new(),
        }
    }
}

/// Possible states for a VM
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum VMState {
    /// VM is being created
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Create a new VM

### enum VMState

#### Definition

```rust
pub enum VMState {
    /// VM is being created
    Creating,
    /// VM is running
    Running,
    /// VM is stopped
    Stopped,
    /// VM is being terminated
    Terminating,
    /// VM has been terminated
    Terminated,
    /// VM is in error state
    Error,
}
```

#### Documentation

Possible states for a VM

### trait Director

#### Definition

```rust
pub trait Director: Send + Sync + std::fmt::Debug {
    /// Get the unique ID of this director
    async fn id(&self) -> String;
    
    /// Get the nodes managed by this director
    async fn get_nodes(&self) -> Result<Vec<Node>, AutoscalerError>;
    
    /// Get information about a specific node
    async fn get_node(&self, node_id: &str) -> Result<Node, AutoscalerError>;
    
    /// Create a new VM on a specific node
    async fn create_vm(&self, node_id: &str, name: &str, cpu: u32, memory: u32, storage: u32) 
        -> Result<VM, AutoscalerError>;
    
    /// Terminate a VM
    async fn terminate_vm(&self, vm_id: &str) -> Result<(), AutoscalerError>;
    
    /// Get information about a specific VM
    async fn get_vm(&self, vm_id: &str) -> Result<VM, AutoscalerError>;
    
    /// Get all VMs managed by this director
    async fn get_vms(&self) -> Result<Vec<VM>, AutoscalerError>;
    
    /// Get metrics for a specific VM
    async fn get_vm_metrics(&self, vm_id: &str) -> Result<HashMap<String, f32>, AutoscalerError>;
}
```

#### Documentation

Interface for a director that manages VM operations on nodes

### struct CloudDirector

#### Definition

```rust
pub struct CloudDirector {
    /// Unique ID of this director
    id: String,
    /// Name of the cloud provider
    provider: String,
    /// Region for this cloud provider
    region: String,
    /// Simulated nodes for this director
    nodes: Arc<Mutex<HashMap<String, Node>>>,
    /// Simulated VMs for this director
    vms: Arc<Mutex<HashMap<String, VM>>>,
}
```

#### Documentation

Implementation of a cloud director (AWS, Azure, GCP)

### fn new

#### Definition

```rust
    pub fn new(id: String, provider: String, region: String) -> Self {
        let mut nodes = HashMap::new();
        
        // Create a single "infinite" capacity cloud node
        let node_id = format!("{}-{}-node", provider, region);
        let node = Node::new_cloud(
            node_id.clone(),
            format!("{} {} Default Node", provider, region),
            id.clone(),
        );
        
        nodes.insert(node_id, node);
        
        Self {
            id,
            provider,
            region,
            nodes: Arc::new(Mutex::new(nodes)),
            vms: Arc::new(Mutex::new(HashMap::new())),
        }
    }
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Create a new cloud director

### enum MetricThreshold

#### Definition

```rust
pub enum MetricThreshold {
    Float(f32),
    Integer(i64),
    Boolean(bool),
}
```

#### Documentation

Possible threshold types for metrics

### enum ScalingAction

#### Definition

```rust
pub enum ScalingAction {
    ScaleUp,
    ScaleDown,
    NoAction,
}
```

#### Documentation

Represents a scaling action to be taken

### struct ScalingPolicy

#### Definition

```rust
pub struct ScalingPolicy {
    /// The maximum number of worker nodes allowed in the cluster
    pub max_worker_count: usize,
    /// The minimum number of worker nodes allowed in the cluster
    pub min_worker_count: usize,
    /// The cooldown period between scaling actions
    pub cooldown_period: Duration,
    /// Custom metrics and their thresholds for scaling decisions
    pub metrics_thresholds: HashMap<String, MetricThreshold>,
    /// Number of workers to add during scale up
    pub scale_up_increment: usize,
    /// Number of workers to remove during scale down
    pub scale_down_increment: usize,
    /// Time to wait before considering a scale down action
    pub scale_down_delay: Duration,
    /// Maximum percentage of workers that can be scaled down at once
    pub max_scale_down_percentage: f32,
    /// Whether to enable automatic scaling
    pub autoscaling_enabled: bool,
}
```

#### Documentation

Configuration for scaling operations

### struct WorkerAutoscaler

#### Definition

```rust
pub struct WorkerAutoscaler {
    /// The current number of worker nodes in the cluster
    pub current_worker_count: usize,
    /// The desired number of worker nodes in the cluster
    pub desired_worker_count: usize,
    /// The scaling policy to be used for autoscaling
    pub scaling_policy: ScalingPolicy,
    /// The last time a scaling action was performed
    pub last_scaling_time: Instant,
    /// The last time metrics were evaluated
    pub last_evaluation_time: Instant,
    /// Time when scale down evaluation started
    pub scale_down_evaluation_start: Option<Instant>,
    /// History of scaling actions
    scaling_history: Vec<(Instant, ScalingAction)>,
    /// Directors managing the nodes
    directors: HashMap<String, Arc<dyn Director>>,
    /// VMs running on nodes, by VM ID
    vms: HashMap<String, VM>,
    /// Node resource information
    nodes: HashMap<String, Node>,
    /// Default VM configuration
    default_vm_config: VMConfig,
    /// Default node preference for new VMs
    preferred_node_type: NodeType,
    /// VM template for creating new VMs
    vm_template: VMTemplate,
    /// Metrics collector for gathering VM and node metrics
    metrics_collector: Option<Arc<dyn MetricsCollector>>,
}
```

#### Documentation

Implementation of the worker autoscaler

### struct VMConfig

#### Definition

```rust
pub struct VMConfig {
    /// CPU cores for each VM
    pub cpu: u32,
    /// Memory in MB for each VM
    pub memory: u32,
    /// Storage in GB for each VM
    pub storage: u32,
    /// Additional configuration options
    pub options: HashMap<String, String>,
}
```

#### Documentation

Configuration for VM creation

### struct VMTemplate

#### Definition

```rust
pub struct VMTemplate {
    /// Base name for VMs created from this template
    pub base_name: String,
    /// VM configuration
    pub config: VMConfig,
    /// Additional tags to apply to VMs
    pub tags: HashMap<String, String>,
}
```

#### Documentation

Template for creating new VMs

### trait MetricsCollector

#### Definition

```rust
pub trait MetricsCollector: Send + Sync + std::fmt::Debug {
    /// Collect metrics from a specific VM
    async fn collect_vm_metrics(&self, vm_id: &str) -> Result<HashMap<String, f32>, AutoscalerError>;
    
    /// Collect metrics from a specific node
    async fn collect_node_metrics(&self, node_id: &str) -> Result<HashMap<String, f32>, AutoscalerError>;
    
    /// Collect aggregate metrics for all VMs and nodes
    async fn collect_aggregate_metrics(&self) -> Result<HashMap<String, f32>, AutoscalerError>;
}
```

#### Documentation

Interface for collecting metrics from VMs and nodes

### fn new

#### Definition

```rust
    pub fn new(current_worker_count: usize, desired_worker_count: usize, scaling_policy: ScalingPolicy) -> Self {
        info!("Initializing WorkerAutoscaler with current_count={}, desired_count={}, policy={:?}", 
             current_worker_count, desired_worker_count, scaling_policy);
        
        Self {
            current_worker_count,
            desired_worker_count,
            scaling_policy,
            last_scaling_time: Instant::now(),
            last_evaluation_time: Instant::now(),
            scale_down_evaluation_start: None,
            scaling_history: Vec::with_capacity(100),
            directors: HashMap::new(),
            vms: HashMap::new(),
            nodes: HashMap::new(),
            default_vm_config: VMConfig::default(),
            preferred_node_type: NodeType::Cloud, // Default to cloud nodes
            vm_template: VMTemplate::default(),
            metrics_collector: None,
        }
    }
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Creates a new instance of the WorkerAutoscaler.  Initializes the autoscaler with the current number of workers, desired number of workers, and the scaling policy to be used for autoscaling. 

##### Arguments

* `current_worker_count` - The current number of worker nodes in the cluster.
* `desired_worker_count` - The desired number of worker nodes in the cluster.
* `scaling_policy` - The scaling policy to be used for autoscaling.
### fn add_director

#### Definition

```rust
    pub fn add_director(&mut self, director: Arc<dyn Director>) {
        let director_id = futures::executor::block_on(director.id());
        info!("Adding director {} to autoscaler", director_id);
        self.directors.insert(director_id, director);
    }
    
    /// Configures the metrics collector for gathering performance metrics.
    ///
    /// # Arguments
    /// * `collector` - The metrics collector implementation to use
    pub fn set_metrics_collector(&mut self, collector: Arc<dyn MetricsCollector>) {
        info!("Setting metrics collector for autoscaler");
        self.metrics_collector = Some(collector);
    }
    
    /// Sets the VM template to use when creating new worker nodes.
    ///
    /// # Arguments
    /// * `template` - The template containing VM configuration details
    pub fn set_vm_template(&mut self, template: VMTemplate) {
        info!("Setting VM template: {:?}", template);
    // ... function body
}
```

#### Documentation

Registers a new director with the autoscaler.  Directors are responsible for managing VMs and nodes in different environments. 

##### Arguments

* `director` - The director implementation to add
### fn set_metrics_collector

#### Definition

```rust
    pub fn set_metrics_collector(&mut self, collector: Arc<dyn MetricsCollector>) {
        info!("Setting metrics collector for autoscaler");
        self.metrics_collector = Some(collector);
    }
    
    /// Sets the VM template to use when creating new worker nodes.
    ///
    /// # Arguments
    /// * `template` - The template containing VM configuration details
    pub fn set_vm_template(&mut self, template: VMTemplate) {
        info!("Setting VM template: {:?}", template);
        self.vm_template = template;
    }
    
    /// Configures the preferred type of node (e.g., Cloud, Edge) for new VMs.
    ///
    /// # Arguments
    /// * `node_type` - The preferred node type to use
    pub fn set_preferred_node_type(&mut self, node_type: NodeType) {
        info!("Setting preferred node type: {:?}", node_type);
        self.preferred_node_type = node_type;
    // ... function body
}
```

#### Documentation

Configures the metrics collector for gathering performance metrics. 

##### Arguments

* `collector` - The metrics collector implementation to use
### fn set_vm_template

#### Definition

```rust
    pub fn set_vm_template(&mut self, template: VMTemplate) {
        info!("Setting VM template: {:?}", template);
        self.vm_template = template;
    }
    
    /// Configures the preferred type of node (e.g., Cloud, Edge) for new VMs.
    ///
    /// # Arguments
    /// * `node_type` - The preferred node type to use
    pub fn set_preferred_node_type(&mut self, node_type: NodeType) {
        info!("Setting preferred node type: {:?}", node_type);
        self.preferred_node_type = node_type;
    }
    
    /// Queries all registered directors to discover available nodes.
    ///
    /// Updates the internal node registry with the discovered nodes.
    ///
    /// # Returns
    /// * `Result<(), AutoscalerError>` - Success or error if discovery fails
    pub async fn discover_nodes(&mut self) -> Result<(), AutoscalerError> {
    // ... function body
}
```

#### Documentation

Sets the VM template to use when creating new worker nodes. 

##### Arguments

* `template` - The template containing VM configuration details
### fn set_preferred_node_type

#### Definition

```rust
    pub fn set_preferred_node_type(&mut self, node_type: NodeType) {
        info!("Setting preferred node type: {:?}", node_type);
        self.preferred_node_type = node_type;
    }
    
    /// Queries all registered directors to discover available nodes.
    ///
    /// Updates the internal node registry with the discovered nodes.
    ///
    /// # Returns
    /// * `Result<(), AutoscalerError>` - Success or error if discovery fails
    pub async fn discover_nodes(&mut self) -> Result<(), AutoscalerError> {
        info!("Discovering nodes from all directors");
        
        for (director_id, director) in &self.directors {
            info!("Discovering nodes from director {}", director_id);
            
            match director.get_nodes().await {
                Ok(nodes) => {
                    for node in nodes {
                        info!("Found node {} ({}) from director {}", node.id, node.name, director_id);
    // ... function body
}
```

#### Documentation

Configures the preferred type of node (e.g., Cloud, Edge) for new VMs. 

##### Arguments

* `node_type` - The preferred node type to use
### async fn discover_nodes

#### Definition

```rust
    pub async fn discover_nodes(&mut self) -> Result<(), AutoscalerError> {
        info!("Discovering nodes from all directors");
        
        for (director_id, director) in &self.directors {
            info!("Discovering nodes from director {}", director_id);
            
            match director.get_nodes().await {
                Ok(nodes) => {
                    for node in nodes {
                        info!("Found node {} ({}) from director {}", node.id, node.name, director_id);
                        self.nodes.insert(node.id.clone(), node);
                    }
                },
                Err(err) => {
                    error!("Failed to discover nodes from director {}: {}", director_id, err);
                }
            }
        }
        
        info!("Discovered {} nodes from directors", self.nodes.len());
        Ok(())
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Queries all registered directors to discover available nodes.  Updates the internal node registry with the discovered nodes. 

##### Returns

* `Result<(), AutoscalerError>` - Success or error if discovery fails
### async fn discover_vms

#### Definition

```rust
    pub async fn discover_vms(&mut self) -> Result<(), AutoscalerError> {
        info!("Discovering VMs from all directors");
        self.vms.clear();
        
        for (director_id, director) in &self.directors {
            info!("Discovering VMs from director {}", director_id);
            
            match director.get_vms().await {
                Ok(vms) => {
                    for vm in vms {
                        if vm.state == VMState::Running {
                            info!("Found VM {} ({}) on node {}", vm.id, vm.name, vm.node_id);
                            self.vms.insert(vm.id.clone(), vm);
                        }
                    }
                },
                Err(err) => {
                    error!("Failed to discover VMs from director {}: {}", director_id, err);
                }
            }
        }
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Queries all registered directors to discover running VMs.  Updates the internal VM registry and current worker count. 

##### Returns

* `Result<(), AutoscalerError>` - Success or error if discovery fails
### async fn scale_up

#### Definition

```rust
    pub async fn scale_up(&mut self) -> Result<usize, AutoscalerError> {
        let old_count = self.current_worker_count;
        let increment = self.scaling_policy.scale_up_increment;
        let target_count = std::cmp::min(
            old_count + increment,
            self.scaling_policy.max_worker_count
        );
        
        let to_add = target_count - old_count;
        
        if to_add == 0 {
            info!("Already at maximum worker count ({}), not scaling up", old_count);
            return Ok(0);
        }
        
        info!("Scaling up from {} to {} workers (adding {})", 
              old_count, target_count, to_add);
        
        let mut added = 0;
        
        // Create new VMs
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Increases the number of worker nodes by creating new VMs.  Follows scaling policy limits and resource availability constraints. 

##### Returns

* `Result<usize, AutoscalerError>` - Number of workers added or error
### async fn scale_down

#### Definition

```rust
    pub async fn scale_down(&mut self) -> Result<usize, AutoscalerError> {
        let old_count = self.current_worker_count;
        
        // Calculate the maximum number of workers that can be removed based on percentage
        let max_removal_by_percentage = 
            (old_count as f32 * self.scaling_policy.max_scale_down_percentage).floor() as usize;
        
        let max_removal = std::cmp::min(
            self.scaling_policy.scale_down_increment,
            max_removal_by_percentage
        );
        
        let target_count = std::cmp::max(
            old_count.saturating_sub(max_removal),
            self.scaling_policy.min_worker_count
        );
        
        let to_remove = old_count - target_count;
        
        if to_remove == 0 {
            info!("Already at minimum worker count ({}), not scaling down", old_count);
    // ... function body
}
```

#### Documentation

Decreases the number of worker nodes by terminating VMs.  Follows scaling policy limits and selects oldest VMs for termination. 

##### Returns

* `Result<usize, AutoscalerError>` - Number of workers removed or error
### fn get_scaling_history

#### Definition

```rust
    pub fn get_scaling_history(&self) -> &[(Instant, ScalingAction)] {
        &self.scaling_history
    }
    

    /// Calculates current autoscaling statistics and metrics.
    ///
    /// # Returns
    /// * `HashMap<String, f32>` - Map of statistic names to values
    pub fn get_scaling_stats(&self) -> HashMap<String, f32> {
        let mut stats = HashMap::new();
        
        // Calculate time since last scaling action
        stats.insert(
            "time_since_last_scaling_secs".to_string(), 
            self.last_scaling_time.elapsed().as_secs() as f32
        );
        
        // Calculate time since last evaluation
        stats.insert(
            "time_since_last_evaluation_secs".to_string(), 
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Retrieves the recent scaling operations history. 

##### Returns

* `&[(Instant, ScalingAction)]` - List of timestamps and scaling actions
### fn get_scaling_stats

#### Definition

```rust
    pub fn get_scaling_stats(&self) -> HashMap<String, f32> {
        let mut stats = HashMap::new();
        
        // Calculate time since last scaling action
        stats.insert(
            "time_since_last_scaling_secs".to_string(), 
            self.last_scaling_time.elapsed().as_secs() as f32
        );
        
        // Calculate time since last evaluation
        stats.insert(
            "time_since_last_evaluation_secs".to_string(), 
            self.last_evaluation_time.elapsed().as_secs() as f32
        );
        
        // Calculate current utilization percentage 
        stats.insert(
            "worker_utilization_percentage".to_string(),
            (self.current_worker_count as f32 / self.scaling_policy.max_worker_count as f32) * 100.0
        );
        
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Calculates current autoscaling statistics and metrics. 

##### Returns

* `HashMap<String, f32>` - Map of statistic names to values
### fn check_scaling

#### Definition

```rust
    pub fn check_scaling(&mut self, current_metrics: &HashMap<String, f32>) -> Result<ScalingAction, AutoscalerError> {
        // Don't scale if autoscaling is disabled
        if !self.scaling_policy.autoscaling_enabled {
            return Ok(ScalingAction::NoAction);
        }

        // Don't scale if we're in cooldown period
        if self.last_scaling_time.elapsed() < self.scaling_policy.cooldown_period {
            return Ok(ScalingAction::NoAction);
        }

        // Check if we need to scale up
        if let Some(_metric) = self.should_scale_up(current_metrics)? {
            if self.current_worker_count < self.scaling_policy.max_worker_count {
                // Reset scale down evaluation
                self.scale_down_evaluation_start = None;
                self.current_worker_count += self.scaling_policy.scale_up_increment;
                return Ok(ScalingAction::ScaleUp);
            }
        }

    // ... function definition continues
    // ... function body
}
```

#### Documentation

Evaluates current metrics and determines if scaling is needed.  Considers cooldown periods and scaling limits when making decisions. 

##### Arguments

* `current_metrics` - Current system metrics
##### Returns

* `Result<ScalingAction, AutoscalerError>` - Required scaling action or error
### fn create_default_cpu_memory_scaling_policy

#### Definition

```rust
pub fn create_default_cpu_memory_scaling_policy() -> ScalingPolicy {
    let mut policy = ScalingPolicy::default();
    
    let mut thresholds = HashMap::new();
    thresholds.insert("cpu_utilization".to_string(), MetricThreshold::Float(70.0));
    thresholds.insert("memory_utilization".to_string(), MetricThreshold::Float(80.0));
    
    policy.metrics_thresholds = thresholds;
    policy
    // ... function body
}
```

