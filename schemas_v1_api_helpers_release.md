# release (src/schemas/v1/api/helpers)

Path: `src/schemas/v1/api/helpers/release.rs`

## Table of Contents

* [async fn release](#async-fn-release)

## Public Items

### async fn release

#### Definition

```rust
pub async fn release<'a>(
    app_id: String,
    release_version: String,
    content_type: &ContentType,
    data: Data<'a>,
) -> Result<Status, Status> {
    // ... function body
}
```

