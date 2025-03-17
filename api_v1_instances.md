# instances (src/api/v1)

Path: `src/api/v1/instances.rs`

## Table of Contents

* [async fn list_instances](#async-fn-list_instances)
* [async fn get_instance](#async-fn-get_instance)

## Public Items

### async fn list_instances

#### Definition

```rust
pub async fn list_instances(pool: &State<sqlx::Pool<MySql>>, app_id: i64) -> Json<Vec<Instance>> {
    let instances = db::instance::list_instances(pool, app_id).await.unwrap();
```

### async fn get_instance

#### Definition

```rust
pub async fn get_instance(pool: &State<sqlx::Pool<MySql>>, instance_id: i64) -> Json<Instance> {
    let instance = db::instance::get_instance_by_id(pool, instance_id)
        .await
        .unwrap();
```

