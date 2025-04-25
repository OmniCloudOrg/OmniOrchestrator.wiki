# storage (src/db/v1/queries)

Path: `src/db/v1/queries/storage.rs`

## Table of Contents

* [async fn list_storage_volumes_paginated](#async-fn-list_storage_volumes_paginated)
* [async fn count_storage_volumes](#async-fn-count_storage_volumes)

## Public Items

### async fn list_storage_volumes_paginated

#### Definition

```rust
pub async fn list_storage_volumes_paginated(
    pool: &Pool<MySql>,
    start_id: i64,
    end_id: i64,
) -> anyhow::Result<Vec<StorageVolume>> {
    // ... function body
}
```

#### Documentation

Retrieves a paginated list of storage volumes using `WHERE id BETWEEN`

### async fn count_storage_volumes

#### Definition

```rust
pub async fn count_storage_volumes(pool: &Pool<MySql>)
-> anyhow::Result<i64> {
    // ... function body
}
```

#### Documentation

Retrieves the total count of storage volumes

