# regions (src/api/v1)

Path: `src/api/v1/regions.rs`

## Table of Contents

* [struct CreateRegionRequest](#createregionrequest)
* [struct UpdateRegionRequest](#updateregionrequest)
* [async fn list_regions](#list_regions)

## Public Items

## All Public Items

### struct CreateRegionRequest

```rust
pub struct CreateRegionRequest {
    name: String,
    display_name: String,
    provider: String,
    provider_region: Option<String>,
    location: Option<String>,
    coordinates: Option<String>, // Will need conversion to POINT in DB layer
    status: Option<String>, // ENUM('active', 'maintenance', 'offline', 'deprecated')
    is_public: Option<bool>,
    class: Option<String>,
}
```

### struct UpdateRegionRequest

```rust
pub struct UpdateRegionRequest {
    name: String,
    description: String,
    url: String,
    org_id: i64,
}
```

### async fn list_regions

```rust
pub async fn list_regions(
    pool: &State<sqlx::Pool<MySql>>,
    page: Option<i64>,
    per_page: Option<i64>,
) -> Json<Vec<Region>> {
    // ... implementation
}
```

