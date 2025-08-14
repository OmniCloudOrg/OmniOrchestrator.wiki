# resource_types (src/schemas/v1/api/cost)

Path: `src/schemas/v1/api/cost/resource_types.rs`

## Table of Contents

* [async fn list_resource_types](#async-fn-list_resource_types)
* [async fn count_resource_types](#async-fn-count_resource_types)
* [async fn get_resource_type](#async-fn-get_resource_type)
* [async fn create_resource_type](#async-fn-create_resource_type)
* [async fn update_resource_type](#async-fn-update_resource_type)
* [async fn delete_resource_type](#async-fn-delete_resource_type)

## Public Items

### async fn list_resource_types

#### Definition

```rust
pub async fn list_resource_types(
    platform_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

List all resource types with pagination support.

### async fn count_resource_types

#### Definition

```rust
pub async fn count_resource_types(
    platform_id: i64,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<i64>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Count the total number of resource types.

### async fn get_resource_type

#### Definition

```rust
pub async fn get_resource_type(
    platform_id: i64,
    id: i32,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<ResourceType>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get a specific resource type by ID.

### async fn create_resource_type

#### Definition

```rust
pub async fn create_resource_type(
    platform_id: i64,
    request: Json<CreateResourceTypeRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<ResourceType>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Create a new resource type.

### async fn update_resource_type

#### Definition

```rust
pub async fn update_resource_type(
    platform_id: i64,
    id: i32,
    request: Json<UpdateResourceTypeRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<ResourceType>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Update an existing resource type.

### async fn delete_resource_type

#### Definition

```rust
pub async fn delete_resource_type(
    platform_id: i64,
    id: i32,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Delete a resource type.

