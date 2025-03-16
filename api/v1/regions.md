# regions

Path: `src/api/v1/regions.rs`

## Table of Contents

* [struct UpdateRegionRequest ](#struct-UpdateRegionRequest-)
* [async fn list_regions](#async-fn-list_regions)

# Public Items

## struct UpdateRegionRequest 

```rust
pub struct UpdateRegionRequest {
```

    The name of the region, e.g. 'us-east-1'
    A human-friendly name for the region, e.g. 'US East'
    What provider is responsible for this region? eg. 'kubernetes', 'docker', 'aws', 'gcp', 'azure', 'detee'
    What does your cloud provicer call this region? e.g. 'us-east-1'
    Country / State / province / City in which the data center is located
    Coordinates for the region, can be used for geolocation or mapping
    The status of the region, can be used to indicate if the region is usable or not
    Can be used to indicate if the region is visible and usable to all orgs
    If you have multiple types of regions, for certain kinds of compute optimization

    The name of the region, e.g. 'us-east-1'
    A human-friendly name for the region, e.g. 'US East'
    What provider is responsible for this region? eg. 'kubernetes', 'docker', 'aws', 'gcp', 'azure', 'detee'
    What does your cloud provicer call this region? e.g. 'us-east-1'
    Country / State / province / City in which the data center is located
    Coordinates for the region, can be used for geolocation or mapping
    The status of the region, can be used to indicate if the region is usable or not
    Can be used to indicate if the region is visible and usable to all orgs
    If you have multiple types of regions, for certain kinds of compute optimization

## async fn list_regions

```rust
pub async fn list_regions(
    pool: &State<sqlx::Pool<MySql>>,
    page: Option<i64>,
    per_page: Option<i64>,
) -> Json<Vec<Region>> {
```

    The name of the region, e.g. 'us-east-1'
    A human-friendly name for the region, e.g. 'US East'
    What provider is responsible for this region? eg. 'kubernetes', 'docker', 'aws', 'gcp', 'azure', 'detee'
    What does your cloud provicer call this region? e.g. 'us-east-1'
    Country / State / province / City in which the data center is located
    Coordinates for the region, can be used for geolocation or mapping
    The status of the region, can be used to indicate if the region is usable or not
    Can be used to indicate if the region is visible and usable to all orgs
    If you have multiple types of regions, for certain kinds of compute optimization

    The name of the region, e.g. 'us-east-1'
    A human-friendly name for the region, e.g. 'US East'
    What provider is responsible for this region? eg. 'kubernetes', 'docker', 'aws', 'gcp', 'azure', 'detee'
    What does your cloud provicer call this region? e.g. 'us-east-1'
    Country / State / province / City in which the data center is located
    Coordinates for the region, can be used for geolocation or mapping
    The status of the region, can be used to indicate if the region is usable or not
    Can be used to indicate if the region is visible and usable to all orgs
    If you have multiple types of regions, for certain kinds of compute optimization

