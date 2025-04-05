# app_autoscaler (src/app_autoscaler)

Path: `src/app_autoscaler/app_autoscaler.rs`

## Table of Contents

* [struct AppAutoscaler](#struct-AppAutoscaler)
* [fn new](#fn-new)
* [fn add_agent](#fn-add_agent)
* [fn set_metrics_collector](#fn-set_metrics_collector)
* [fn set_app_template](#fn-set_app_template)
* [fn set_preferred_node_type](#fn-set_preferred_node_type)
* [async fn discover_nodes](#async-fn-discover_nodes)
* [async fn discover_app_instances](#async-fn-discover_app_instances)
* [async fn scale_up](#async-fn-scale_up)
* [async fn scale_down](#async-fn-scale_down)
* [fn get_scaling_history](#fn-get_scaling_history)
* [fn get_scaling_stats](#fn-get_scaling_stats)
* [fn check_scaling](#fn-check_scaling)

## Public Items

### struct AppAutoscaler

#### Definition

```rust
pub struct AppAutoscaler {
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
    /// Agents managing the nodes
    agents: HashMap<String, Arc<dyn Agent>>,
    /// App instances running on nodes, by instance ID
    instances: HashMap<String, AppInstance>,
    /// Node resource information
    nodes: HashMap<String, Node>,
    /// Default app configuration
    default_app_config: AppConfig,
    /// Default node preference for new app instances
    preferred_node_type: NodeType,
    /// App template for creating new app instances
    app_template: AppTemplate,
    /// Metrics collector for gathering app instance and node metrics
    metrics_collector: Option<Arc<dyn MetricsCollector>>,
}
```

#### Documentation

Implementation of the app autoscaler

### fn new

#### Definition

```rust
    pub fn new(current_worker_count: usize, desired_worker_count: usize, scaling_policy: ScalingPolicy) -> Self {
        info!("Initializing AppAutoscaler with current_count={}, desired_count={}, policy={:?}", 
             current_worker_count, desired_worker_count, scaling_policy);
```

#### Documentation

Creates a new instance of the AppAutoscaler.  Initializes the autoscaler with the current number of workers, desired number of workers, and the scaling policy to be used for autoscaling. 

##### Arguments

* `current_worker_count` - The current number of worker nodes in the cluster.
* `desired_worker_count` - The desired number of worker nodes in the cluster.
* `scaling_policy` - The scaling policy to be used for autoscaling.
### fn add_agent

#### Definition

```rust
    pub fn add_agent(&mut self, agent: Arc<dyn Agent>) {
        let agent_id = futures::executor::block_on(agent.id());
```

#### Documentation

Registers a new agent with the autoscaler.  Agents are responsible for managing app instances and nodes in different environments. 

##### Arguments

* `agent` - The agent implementation to add
### fn set_metrics_collector

#### Definition

```rust
    pub fn set_metrics_collector(&mut self, collector: Arc<dyn MetricsCollector>) {
        info!("Setting metrics collector for autoscaler");
```

#### Documentation

Configures the metrics collector for gathering performance metrics. 

##### Arguments

* `collector` - The metrics collector implementation to use
### fn set_app_template

#### Definition

```rust
    pub fn set_app_template(&mut self, template: AppTemplate) {
        info!("Setting app template: {:?}", template);
```

#### Documentation

Sets the app template to use when creating new worker nodes. 

##### Arguments

* `template` - The template containing app configuration details
### fn set_preferred_node_type

#### Definition

```rust
    pub fn set_preferred_node_type(&mut self, node_type: NodeType) {
        info!("Setting preferred node type: {:?}", node_type);
```

#### Documentation

Configures the preferred type of node (e.g., Cloud, Edge) for new app instances. 

##### Arguments

* `node_type` - The preferred node type to use
### async fn discover_nodes

#### Definition

```rust
    pub async fn discover_nodes(&mut self) -> Result<(), AutoscalerError> {
        info!("Discovering nodes from all agents");
```

#### Documentation

Queries all registered agents to discover available nodes.  Updates the internal node registry with the discovered nodes. 

##### Returns

* `Result<(), AutoscalerError>` - Success or error if discovery fails
### async fn discover_app_instances

#### Definition

```rust
    pub async fn discover_app_instances(&mut self) -> Result<(), AutoscalerError> {
        info!("Discovering app instances from all agents");
```

#### Documentation

Queries all registered agents to discover running app instances.  Updates the internal app instance registry and current worker count. 

##### Returns

* `Result<(), AutoscalerError>` - Success or error if discovery fails
### async fn scale_up

#### Definition

```rust
    pub async fn scale_up(&mut self) -> Result<usize, AutoscalerError> {
        let old_count = self.current_worker_count;
```

#### Documentation

Increases the number of worker nodes by creating new app instances.  Follows scaling policy limits and resource availability constraints. 

##### Returns

* `Result<usize, AutoscalerError>` - Number of workers added or error
### async fn scale_down

#### Definition

```rust
    pub async fn scale_down(&mut self) -> Result<usize, AutoscalerError> {
        let old_count = self.current_worker_count;
```

#### Documentation

Decreases the number of worker nodes by terminating app instances.  Follows scaling policy limits and selects oldest app instances for termination. 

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
    // ... function body
}
```

#### Documentation

Evaluates current metrics and determines if scaling is needed.  Considers cooldown periods and scaling limits when making decisions. 

##### Arguments

* `current_metrics` - Current system metrics
##### Returns

* `Result<ScalingAction, AutoscalerError>` - Required scaling action or error
