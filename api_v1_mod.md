# mod (src/api/v1)

Path: `src/api/v1/mod.rs`

## Public Items

* `pub mod apps;`
* `pub mod audit_log;`
* `pub mod builds;`
* `pub mod deploy;`
* `pub mod helpers;`
* `pub mod instances;`
* `pub mod metadata;`
* `pub mod permissions;`
* `pub mod regions;`
* `pub mod users;`
* `pub fn routes`

## Public API Reference

### pub mod apps;

```rust
pub mod apps;
```

### pub mod audit_log;

```rust
pub mod audit_log;
```

### pub mod builds;

```rust
pub mod builds;
```

### pub mod deploy;

```rust
pub mod deploy;
```

### pub mod helpers;

```rust
pub mod helpers;
```

### pub mod instances;

```rust
pub mod instances;
```

### pub mod metadata;

```rust
pub mod metadata;
```

### pub mod permissions;

```rust
pub mod permissions;
```

### pub mod regions;

```rust
pub mod regions;
```

### pub mod users;

```rust
pub mod users;
```

### fn routes() -> Vec<rocket::Route> {
    routes![
 ...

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
        // permissions
        list_permission,
        get_permission_by_id,
        create_permission,
        delete_permission,
        // update_permission,

        // metadata
        get_meta_value,
        set_meta_value,
        // audit log
        create_audit_log,
        list_audit_logs,
        //Builds
        list_builds,
        list_builds_for_app,
        get_build,
        // regions
        list_regions, // get_region,
                     // delete_region,
                     // create_region,
                     // update_region

        // deployments
        //list_deployments
    ]
}
```

