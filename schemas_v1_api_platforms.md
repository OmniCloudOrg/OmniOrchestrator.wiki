# platforms (src/schemas/v1/api)

Path: `src/schemas/v1/api/platforms.rs`

## Table of Contents

* [async fn list_platforms](#async-fn-list_platforms)
* [async fn add_platform](#async-fn-add_platform)
* [async fn remove_platform](#async-fn-remove_platform)

## Public Items

### async fn list_platforms

#### Definition

```rust
pub async fn list_platforms(db_manager: &State<Arc<DatabaseManager>>) -> Json<Vec<Platform>> {
    info!("Listing all platforms");
```

### async fn add_platform

#### Definition

```rust
pub async fn add_platform(
    platform_data: Json<Platform>,
    db_manager: &State<Arc<DatabaseManager>>
) -> Status {
    // ... function body
}
```

### async fn remove_platform

#### Definition

```rust
pub async fn remove_platform(
    platform_id: i64,
    db_manager: &State<Arc<DatabaseManager>>
) -> Status {
    // ... function body
}
```

