# release (src/schemas/v1/api/apps)

Path: `src/schemas/v1/api/apps/release.rs`

## Table of Contents

* [async fn create_release](#async-fn-create_release)

## Public Items

### async fn create_release

#### Definition

```rust
pub async fn create_release(
    platform_id: i64,
    app_id: String,
    release_version: String,
    content_type: &ContentType,
    data: Data<'_>,
    db_manager: &State<Arc<DatabaseManager>>,
) -> Result<Status, Status> {
    // ... function body
}
```

