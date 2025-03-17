# builds (src/api/v1)

Path: `src/api/v1/builds.rs`

## Public Items

* `pub async fn list_builds`
* `pub async fn list_builds_for_app`
* `pub async fn get_build`

## Public API Reference

### pub async fn list_builds(

```rust
pub async fn list_builds(
```

### pub async fn list_builds_for_app(

```rust
pub async fn list_builds_for_app(
```

### async fn get_build(pool: &State<sqlx::Pool<MySql>>...

```rust
pub async fn get_build(pool: &State<sqlx::Pool<MySql>>, build_id: i64) -> Json<Build> {
    let build = db::build::get_build_by_id(pool, build_id).await.unwrap();
```

