# mod (src/api/v1)

Path: `src/api/v1/mod.rs`

## Table of Contents

* [mod apps](#mod-apps)
* [mod alerts](#mod-alerts)
* [mod audit_log](#mod-audit_log)
* [mod builds](#mod-builds)
* [mod deploy](#mod-deploy)
* [mod helpers](#mod-helpers)
* [mod instances](#mod-instances)
* [mod metadata](#mod-metadata)
* [mod permissions](#mod-permissions)
* [mod regions](#mod-regions)
* [mod users](#mod-users)
* [mod platforms](#mod-platforms)
* [mod workers](#mod-workers)
* [mod control](#mod-control)
* [mod metrics](#mod-metrics)
* [mod providers](#mod-providers)
* [mod storage](#mod-storage)
* [mod notifications](#mod-notifications)
* [fn routes](#fn-routes)

## Public Items

### mod apps

#### Definition

```rust
pub mod apps;
```

### mod alerts

#### Definition

```rust
pub mod alerts;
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

### mod permissions

#### Definition

```rust
pub mod permissions;
```

### mod regions

#### Definition

```rust
pub mod regions;
```

### mod users

#### Definition

```rust
pub mod users;
```

### mod platforms

#### Definition

```rust
pub mod platforms;
```

### mod workers

#### Definition

```rust
pub mod workers;
```

### mod control

#### Definition

```rust
pub mod control;
```

### mod metrics

#### Definition

```rust
pub mod metrics;
```

### mod providers

#### Definition

```rust
pub mod providers;
```

### mod storage

#### Definition

```rust
pub mod storage;
```

### mod notifications

#### Definition

```rust
pub mod notifications;
```

### fn routes

#### Definition

```rust
pub fn routes() -> Vec<rocket::Route> {
    routes![
        // apps
        get_app,
        count_apps,
        list_apps,
        create_app,
        release,
        delete_app,
        scale_app,
        start_app,
        stop_app,
        get_app_stats,
        update_app,
        get_app_with_instances,
        // alerts
        list_alerts,
        get_alert,
        create_alert,
        update_alert_status,
        acknowledge_alert,
    // ... function definition continues
    // ... function body
}
```

