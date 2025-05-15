# mod (src/schemas/v1/api)

Path: `src/schemas/v1/api/mod.rs`

## Table of Contents

* [mod alerts](#mod-alerts)
* [mod apps](#mod-apps)
* [mod audit_log](#mod-audit_log)
* [mod builds](#mod-builds)
* [mod control](#mod-control)
* [mod cost](#mod-cost)
* [mod deploy](#mod-deploy)
* [mod helpers](#mod-helpers)
* [mod instances](#mod-instances)
* [mod metadata](#mod-metadata)
* [mod metrics](#mod-metrics)
* [mod notifications](#mod-notifications)
* [mod permissions](#mod-permissions)
* [mod deployments](#mod-deployments)
* [mod index](#mod-index)
* [mod logging](#mod-logging)
* [mod providers](#mod-providers)
* [mod regions](#mod-regions)
* [mod storage](#mod-storage)
* [mod users](#mod-users)
* [mod workers](#mod-workers)
* [mod platforms](#mod-platforms)
* [fn routes](#fn-routes)

## Public Items

### mod alerts

#### Definition

```rust
pub mod alerts;
```

### mod apps

#### Definition

```rust
pub mod apps;
```

### mod audit_log

#### Definition

```rust
pub mod audit_log;
```

### mod builds

#### Definition

```rust
pub mod builds;
```

### mod control

#### Definition

```rust
pub mod control;
```

### mod cost

#### Definition

```rust
pub mod cost;
```

### mod deploy

#### Definition

```rust
pub mod deploy;
```

### mod helpers

#### Definition

```rust
pub mod helpers;
```

### mod instances

#### Definition

```rust
pub mod instances;
```

### mod metadata

#### Definition

```rust
pub mod metadata;
```

### mod metrics

#### Definition

```rust
pub mod metrics;
```

### mod notifications

#### Definition

```rust
pub mod notifications;
```

### mod permissions

#### Definition

```rust
pub mod permissions;
```

### mod deployments

#### Definition

```rust
pub mod deployments;
```

### mod index

#### Definition

```rust
pub mod index;
```

### mod logging

#### Definition

```rust
pub mod logging;
```

### mod providers

#### Definition

```rust
pub mod providers;
```

### mod regions

#### Definition

```rust
pub mod regions;
```

### mod storage

#### Definition

```rust
pub mod storage;
```

### mod users

#### Definition

```rust
pub mod users;
```

### mod workers

#### Definition

```rust
pub mod workers;
```

### mod platforms

#### Definition

```rust
pub mod platforms;
```

### fn routes

#### Definition

```rust
pub fn routes() -> Vec<rocket::Route> {
    routes![
        // apps
        apps::release,
        apps::get_app,
        apps::stop_app,
        apps::list_apps,
        apps::start_app,
        apps::scale_app,
        apps::count_apps,
        apps::create_app,
        apps::update_app,
        apps::delete_app,
        apps::get_app_stats,
        apps::list_instances,
        apps::get_app_with_instances,

        // alerts
        alerts::list_alerts,
        alerts::get_alert,
        alerts::create_alert,
    // ... function definition continues
    // ... function body
}
```

