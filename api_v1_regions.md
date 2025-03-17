# regions (src/api/v1)

Path: `src/api/v1/regions.rs`

## Table of Contents

* [struct CreateRegionRequest](#createregionrequest)
* [struct UpdateRegionRequest](#updateregionrequest)
* [async fn list_regions](#list_regions)

## Public Items

### struct CreateRegionRequest

```rust
pub struct CreateRegionRequest {
    /// The name of the region, e.g. 'us-east-1'
    name: String,
    /// A human-friendly name for the region, e.g. 'US East'
    display_name: String,
    /// What provider is responsible for this region? eg. 'kubernetes', 'docker', 'aws', 'gcp', 'azure', 'detee'
    provider: String,
    /// What does your cloud provicer call this region? e.g. 'us-east-1'
    provider_region: Option<String>,
    /// Country / State / province / City in which the data center is located
    location: Option<String>,
    /// Coordinates for the region, can be used for geolocation or mapping
    coordinates: Option<String>, // Will need conversion to POINT in DB layer
    /// The status of the region, can be used to indicate if the region is usable or not
    status: Option<String>, // ENUM('active', 'maintenance', 'offline', 'deprecated')
    /// Can be used to indicate if the region is visible and usable to all orgs
    is_public: Option<bool>,
    /// If you have multiple types of regions, for certain kinds of compute optimization
    class: Option<String>,
}
```

#### Fields/Variants

* `name: String` - The name of the region, e.g. 'us-east-1'
* `display_name: String` - A human-friendly name for the region, e.g. 'US East'
* `provider: String` - What provider is responsible for this region? eg. 'kubernetes', 'docker', 'aws', 'gcp', 'azure', 'detee'
* `provider_region: Option<String>` - What does your cloud provicer call this region? e.g. 'us-east-1'
* `location: Option<String>` - Country / State / province / City in which the data center is located
* `coordinates: Option<String>` - Coordinates for the region, can be used for geolocation or mapping
* `status: Option<String>` - The status of the region, can be used to indicate if the region is usable or not
* `is_public: Option<bool>` - Can be used to indicate if the region is visible and usable to all orgs
* `class: Option<String>` - If you have multiple types of regions, for certain kinds of compute optimization

### struct UpdateRegionRequest

```rust
pub struct UpdateRegionRequest {
    name: String,
    description: String,
    url: String,
    org_id: i64,
}
```

#### Fields/Variants

* `name: String`
* `description: String`
* `url: String`
* `org_id: i64`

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

