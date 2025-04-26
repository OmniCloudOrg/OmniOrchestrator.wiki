# alert (src/db/v1/queries)

Path: `src/db/v1/queries/alert.rs`

## Table of Contents

* [async fn get_alerts_by_app_id](#async-fn-get_alerts_by_app_id)
* [async fn list_alerts](#async-fn-list_alerts)
* [async fn count_alerts](#async-fn-count_alerts)

## Public Items

### async fn get_alerts_by_app_id

#### Definition

```rust
pub async fn get_alerts_by_app_id(pool: &Pool<MySql>, app_id: Option<i64>) -> anyhow::Result<Vec<Alert>> {
    let query = if let Some(app_id) = app_id {
    // ... function body
}
```

#### Documentation

Retrieves alerts by application ID, optionally filtering by organization ID and region ID. 

##### Arguments

* `pool` - A reference to the database connection pool.
* `app_id` - An optional application ID to filter alerts.
##### Returns

* A vector of `AlertWithApp` containing the alerts associated with the specified application ID.
### async fn list_alerts

#### Definition

```rust
pub async fn list_alerts(pool: &Pool<MySql>, page: i64, per_page: i64) -> anyhow::Result<Vec<Alert>> {
    let offset = page * per_page;
```

#### Documentation

Lists all alerts in the system with pagination support. 

##### Arguments

* `pool` - A reference to the database connection pool.
* `page` - The page number for pagination.
* `per_page` - The number of alerts per page.
##### Returns

* A vector of `Alert` containing the alerts for the specified page.
### async fn count_alerts

#### Definition

```rust
pub async fn count_alerts(pool: &Pool<MySql>) -> anyhow::Result<i64> {
    let query = sqlx::query_scalar::<_, i64>(
        r#"SELECT COUNT(*) FROM alerts"#
    );
```

#### Documentation

Counts the total number of alerts in the system.

