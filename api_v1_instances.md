# instances (src/api/v1)

Path: `src/api/v1/instances.rs`

## Public Items

* `pub async fn list_instances`
* `pub async fn get_instance`

## Public API Reference

### async fn list_instances(pool: &State<sqlx::Pool<My...

```rust
pub async fn list_instances(pool: &State<sqlx::Pool<MySql>>, app_id: i64) -> Json<Vec<Instance>> {
    let instances = db::instance::list_instances(pool, app_id).await.unwrap();
```

### async fn get_instance(pool: &State<sqlx::Pool<MySq...

```rust
pub async fn get_instance(pool: &State<sqlx::Pool<MySql>>, instance_id: i64) -> Json<Instance> {
    let instance = db::instance::get_instance_by_id(pool, instance_id)
        .await
        .unwrap();
```

