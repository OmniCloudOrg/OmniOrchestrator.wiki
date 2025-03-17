# builds (src/api/v1)

Path: `src/api/v1/builds.rs`

## Table of Contents

* [async fn list_builds](#async-fn-list_builds)
* [async fn list_builds_for_app](#async-fn-list_builds_for_app)
* [async fn get_build](#async-fn-get_build)

## Public Items

### async fn list_builds

#### Definition

```rust
pub async fn list_builds(
    pool: &State<sqlx::Pool<MySql>>,
    page: Option<u32>,
    per_page: Option<u32>,
) -> Json<Vec<Build>> {
    // ... function body
}
```

### async fn list_builds_for_app

#### Definition

```rust
pub async fn list_builds_for_app(
    pool: &State<sqlx::Pool<MySql>>,
    app_id: i64,
    page: Option<u32>,
    per_page: Option<u32>,
) -> Json<Vec<Build>> {
    // ... function body
}
```

### async fn get_build

#### Definition

```rust
pub async fn get_build(pool: &State<sqlx::Pool<MySql>>, build_id: i64) -> Json<Build> {
    let build = db::build::get_build_by_id(pool, build_id).await.unwrap();
```

