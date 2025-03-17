# instances (src/api/v1)

Path: `src/api/v1/instances.rs`

## Table of Contents

* [async fn list_instances](#list_instances)
* [async fn get_instance](#get_instance)

## Public Items

### async fn list_instances

```rust
pub async fn list_instances(pool: &State<sqlx::Pool<MySql>>, app_id: i64) -> Json<Vec<Instance>> {
    // ... implementation
}
```

### async fn get_instance

```rust
pub async fn get_instance(pool: &State<sqlx::Pool<MySql>>, instance_id: i64) -> Json<Instance> {
    // ... implementation
}
```

