# budgets (src/schemas/v1/api/cost)

Path: `src/schemas/v1/api/cost/budgets.rs`

## Table of Contents

* [async fn list_cost_budgets](#async-fn-list_cost_budgets)
* [async fn get_cost_budget](#async-fn-get_cost_budget)
* [async fn create_cost_budget](#async-fn-create_cost_budget)
* [async fn update_cost_budget](#async-fn-update_cost_budget)
* [async fn delete_cost_budget](#async-fn-delete_cost_budget)

## Public Items

### async fn list_cost_budgets

#### Definition

```rust
pub async fn list_cost_budgets(
    platform_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

List all cost budgets with pagination support.

### async fn get_cost_budget

#### Definition

```rust
pub async fn get_cost_budget(
    platform_id: i64,
    id: i64,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<CostBudget>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Get a specific cost budget by ID.

### async fn create_cost_budget

#### Definition

```rust
pub async fn create_cost_budget(
    platform_id: i64,
    request: Json<CreateCostBudgetRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
    user: User,
) -> Result<Json<CostBudget>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Create a new cost budget.

### async fn update_cost_budget

#### Definition

```rust
pub async fn update_cost_budget(
    platform_id: i64,
    id: i64,
    request: Json<UpdateCostBudgetRequest>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<CostBudget>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Update an existing cost budget.

### async fn delete_cost_budget

#### Definition

```rust
pub async fn delete_cost_budget(
    platform_id: i64,
    id: i64,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // ... function body
}
```

#### Documentation

Delete a cost budget.

