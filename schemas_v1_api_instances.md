# instances (src/schemas/v1/api)

Path: `src/schemas/v1/api/instances.rs`

## Table of Contents

* [async fn list_instances](#async-fn-list_instances)
* [async fn list_instances_by_region](#async-fn-list_instances_by_region)
* [async fn count_instances](#async-fn-count_instances)
* [async fn get_instance](#async-fn-get_instance)

## Public Items

### async fn list_instances

#### Definition

```rust
pub async fn list_instances(pool: &State<sqlx::Pool<MySql>>, app_id: i64) -> Json<Vec<Instance>> {
    let instances = db::instance::list_instances(pool, app_id).await.unwrap();
```

### async fn list_instances_by_region

#### Definition

```rust
pub async fn list_instances_by_region(
    pool: &State<sqlx::Pool<MySql>>,
    app_id: i64,
    region_id: i64,
    page: Option<i64>,
    per_page: Option<i64>,
) -> Json<Vec<Instance>> {
    // ... function body
}
```

#### Documentation

List all instances by `region_id` and `app_id`

### async fn count_instances

#### Definition

```rust
pub async fn count_instances(pool: &State<sqlx::Pool<MySql>>) -> Json<i64> {
    let count = db::instance::count_instances(pool).await.unwrap();
```

#### Documentation

Count all instances across all applications

### async fn get_instance

#### Definition

```rust
pub async fn get_instance(pool: &State<sqlx::Pool<MySql>>, instance_id: i64) -> Json<Instance> {
    let instance = db::instance::get_instance_by_id(pool, instance_id)
        .await
        .unwrap();
```

