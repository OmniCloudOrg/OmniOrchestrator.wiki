# allocation_tags (src/schemas/v1/api/cost)

Path: `src/schemas/v1/api/cost/allocation_tags.rs`

## Table of Contents

* [async fn get_cost_allocation_tags](#async-fn-get_cost_allocation_tags)
* [async fn create_cost_allocation_tag](#async-fn-create_cost_allocation_tag)
* [async fn delete_cost_allocation_tag](#async-fn-delete_cost_allocation_tag)

## Public Items

### async fn get_cost_allocation_tags

#### Definition

```rust
pub async fn get_cost_allocation_tags(
    platform_id: i64,
    resource_id: i64,
    resource_type: String,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Vec<CostAllocationTag>>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get cost allocation tags for a specific resource.

### async fn create_cost_allocation_tag

#### Definition

```rust
pub async fn create_cost_allocation_tag(
    platform_id: i64,
    request: Json<CreateCostAllocationTagRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<CostAllocationTag>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Create a new cost allocation tag.

### async fn delete_cost_allocation_tag

#### Definition

```rust
pub async fn delete_cost_allocation_tag(
    platform_id: i64,
    id: i64,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Delete a cost allocation tag.

