# metadata (src/db/v1/queries)

Path: `src/db/v1/queries/metadata.rs`

## Table of Contents

* [struct MetadataCache](#metadatacache)

## Public Items

### struct MetadataCache

Cache implementation for metadata to reduce database access.

This cache maintains an in-memory copy of metadata values to minimize
database queries. It provides methods to get and set values, as well as
to refresh the entire cache from the database.

# Fields

* `pool` - Database connection pool for executing queries
* `cache` - In-memory hash map storing key-value pairs

# Thread Safety

This struct is not thread-safe on its own and should either be used from a
single thread or wrapped in a synchronization primitive like `Arc<Mutex<MetadataCache>>`.

# Performance Considerations

The cache can significantly reduce database load for frequently accessed
metadata values, but it can become stale if other processes modify the
metadata table directly. Use `refresh_cache` periodically or after expected
external changes.


```rust
pub pub struct MetadataCache 
```

