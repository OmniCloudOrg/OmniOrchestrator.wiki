# storage (src/api/v1)

Path: `src/api/v1/storage.rs`

## Table of Contents

* [async fn list_storage_volumes_paginated](#async-fn-list_storage_volumes_paginated)
* [async fn count_storage_volumes](#async-fn-count_storage_volumes)

## Public Items

### async fn list_storage_volumes_paginated

#### Definition

```rust
pub async fn list_storage_volumes_paginated(
    pool: &State<sqlx::Pool<MySql>>,
    page: Option<i64>,
    per_page: Option<i64>,
) -> Json<Value> {
    // ... function body
}
```

#### Documentation

Retrieves a paginated list of storage volumes

### async fn count_storage_volumes

#### Definition

```rust
pub async fn count_storage_volumes(
    pool: &State<sqlx::Pool<MySql>>,
) -> Json<Value> {
    // ... function body
}
```

#### Documentation

Retrieves a count of storage volumes

