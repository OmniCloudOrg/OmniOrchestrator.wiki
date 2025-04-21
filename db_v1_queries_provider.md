# provider (src/db/v1/queries)

Path: `src/db/v1/queries/provider.rs`

## Table of Contents

* [async fn get_providers_paginated](#async-fn-get_providers_paginated)
* [async fn get_provider_count](#async-fn-get_provider_count)

## Public Items

### async fn get_providers_paginated

#### Definition

```rust
pub async fn get_providers_paginated(
    pool: &Pool<MySql>,
    page: i64,
    page_size: i64,
) -> anyhow::Result<Vec<Provider>> {
    // ... function body
}
```

#### Documentation

Retrieves a paginated  list of providers from the database.

### async fn get_provider_count

#### Definition

```rust
pub async fn get_provider_count(pool: &Pool<MySql>) -> anyhow::Result<i64> {
    let query = sqlx::query_scalar::<_, i64>("SELECT COUNT(*) FROM providers");
```

#### Documentation

Counts the total number of providers in the database.

