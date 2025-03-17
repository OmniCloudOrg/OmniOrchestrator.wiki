# release (src/api/v1/helpers)

Path: `src/api/v1/helpers/release.rs`

## Table of Contents

* [async fn release](#release)

## Public Items

## All Public Items

### async fn release

```rust
pub async fn release<'a>(
    app_id: String,
    release_version: String,
    content_type: &ContentType,
    data: Data<'a>,
) -> Result<Status, Status> {
    // ... implementation
}
```

