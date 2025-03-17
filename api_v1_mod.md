# mod (src/api/v1)

Path: `src/api/v1/mod.rs`

## Table of Contents

* [mod apps](#apps)
* [mod audit_log](#audit_log)
* [mod builds](#builds)
* [mod deploy](#deploy)
* [mod helpers](#helpers)
* [mod instances](#instances)
* [mod metadata](#metadata)
* [mod permissions](#permissions)
* [mod regions](#regions)
* [mod users](#users)
* [fn routes](#routes)

## Public Items

## All Public Items

### mod apps

```rust
pub mod apps;
```

### mod audit_log

```rust
pub mod audit_log;
```

### mod builds

```rust
pub mod builds;
```

### mod deploy

```rust
pub mod deploy;
```

### mod helpers

```rust
pub mod helpers;
```

### mod instances

```rust
pub mod instances;
```

### mod metadata

```rust
pub mod metadata;
```

### mod permissions

```rust
pub mod permissions;
```

### mod regions

```rust
pub mod regions;
```

### mod users

```rust
pub mod users;
```

### fn routes

```rust
pub fn routes() -> Vec<rocket::Route> {
    routes![
        // apps
        get_app,
        list_apps,
        create_app,
```

