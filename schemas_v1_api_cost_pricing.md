# pricing (src/schemas/v1/api/cost)

Path: `src/schemas/v1/api/cost/pricing.rs`

## Table of Contents

* [async fn list_resource_pricing](#async-fn-list_resource_pricing)
* [async fn get_resource_pricing](#async-fn-get_resource_pricing)
* [async fn create_resource_pricing](#async-fn-create_resource_pricing)
* [async fn update_resource_pricing](#async-fn-update_resource_pricing)
* [async fn delete_resource_pricing](#async-fn-delete_resource_pricing)

## Public Items

### async fn list_resource_pricing

#### Definition

```rust
pub async fn list_resource_pricing(
    platform_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    resource_type_id: Option<i32>,
    provider_id: Option<i64>,
    region_id: Option<i64>,
    pricing_model: Option<String>,
    tier_name: Option<String>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

List resource pricing with pagination and filtering support.

### async fn get_resource_pricing

#### Definition

```rust
pub async fn get_resource_pricing(
    platform_id: i64,
    id: i64,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<ResourcePricing>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get a specific resource pricing entry by ID.

### async fn create_resource_pricing

#### Definition

```rust
pub async fn create_resource_pricing(
    platform_id: i64,
    request: Json<CreateResourcePricingRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<ResourcePricing>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Create a new resource pricing entry.

### async fn update_resource_pricing

#### Definition

```rust
pub async fn update_resource_pricing(
    platform_id: i64,
    id: i64,
    request: Json<UpdateResourcePricingRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<ResourcePricing>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Update an existing resource pricing entry.

### async fn delete_resource_pricing

#### Definition

```rust
pub async fn delete_resource_pricing(
    platform_id: i64,
    id: i64,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Delete a resource pricing entry.

