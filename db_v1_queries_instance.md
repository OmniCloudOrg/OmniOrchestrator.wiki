# instance (src/db/v1/queries)

Path: `src/db/v1/queries/instance.rs`

## Table of Contents

* [async fn list_instances](#async-fn-list_instances)
* [async fn get_instance_by_id](#async-fn-get_instance_by_id)
* [async fn create_instance](#async-fn-create_instance)
* [async fn update_instance_status](#async-fn-update_instance_status)
* [async fn delete_instance](#async-fn-delete_instance)
* [async fn get_running_instances](#async-fn-get_running_instances)
* [async fn count_running_instances](#async-fn-count_running_instances)
* [async fn terminate_all_instances](#async-fn-terminate_all_instances)

# Public Items

## async fn list_instances

```rust
pub async fn list_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Instance>> {
```

Common use cases include:
- Displaying all instances in an application dashboard
- Monitoring resource usage across an application
- Auditing instance allocation and lifecycle

## async fn get_instance_by_id

```rust
pub async fn get_instance_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Instance> {
```

Returns an error if no instance with the given ID exists or if a database
error occurs during the query execution.

## async fn create_instance

```rust
pub async fn create_instance(
    pool: &Pool<MySql>,
    app_id: i64,
    instance_type: &str,
) -> anyhow::Result<Instance> {
```

These states will be updated as the instance progresses through its lifecycle.

## async fn update_instance_status

```rust
pub async fn update_instance_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    instance_status: &str,
    container_id: Option<&str>,
    node_name: Option<&str>,
) -> anyhow::Result<Instance> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn delete_instance

```rust
pub async fn delete_instance(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
```

This function uses a database transaction to ensure atomicity of the operation.
If any part of the operation fails, the entire operation is rolled back.

## async fn get_running_instances

```rust
pub async fn get_running_instances(
    pool: &Pool<MySql>,
    app_id: i64,
) -> anyhow::Result<Vec<Instance>> {
```

Common use cases include:
- Monitoring active compute resources
- Load balancing traffic across running instances
- Determining if auto-scaling is necessary
- Checking application health through instance distribution

## async fn count_running_instances

```rust
pub async fn count_running_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<i64> {
```

Common use cases include:
- Auto-scaling decisions based on current instance count
- Monitoring application capacity
- Enforcing instance limits based on account tier
- Billing calculations based on active instance time

## async fn terminate_all_instances

```rust
pub async fn terminate_all_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<()> {
```

Common scenarios for using this function include:
- Application shutdown or decommissioning
- Emergency resource release during cost overruns
- Preparing for maintenance or major version upgrades
- Responding to security incidents requiring isolation

