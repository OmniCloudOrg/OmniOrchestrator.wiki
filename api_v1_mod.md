# mod (src/api/v1)

Path: `src/api/v1/mod.rs`

## Table of Contents

* [mod apps](#mod-apps)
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
* [mod cli](#mod-cli)
* [fn routes](#fn-routes)

## Public Items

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

### mod cli

#### Definition

```rust
pub mod cli;
```

### fn routes

#### Definition

```rust
pub fn routes() -> Vec<rocket::Route> {
    routes![
        // apps
        get_app,
        list_apps,
        create_app,
        release,
        delete_app,
        scale_app,
        start_app,
        stop_app,
        get_app_stats,
        update_app,
        // instances
        list_instances,
        get_instance,
        // deploy
        deploy_permissions,
        // users
        handle_create_user,
        handle_login,
    // ... function definition continues
    // ... function body
}
```

