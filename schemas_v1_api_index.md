# index (src/schemas/v1/api)

Path: `src/schemas/v1/api/index.rs`

## Table of Contents

* [struct RouteInfo](#struct-RouteInfo)
* [struct RoutesResponse](#struct-RoutesResponse)
* [struct RoutesCollection](#struct-RoutesCollection)
* [fn new](#fn-new)
* [fn add_route](#fn-add_route)
* [fn get_routes](#fn-get_routes)
* [fn collect_routes](#fn-collect_routes)
* [fn routes_ui](#fn-routes_ui)

## Public Items

### struct RouteInfo

#### Definition

```rust
pub struct RouteInfo {
    /// Path of the route
    path: String,
    /// HTTP methods supported by the route
    methods: Vec<String>,
}
```

#### Documentation

Route information structure for API documentation

### struct RoutesResponse

#### Definition

```rust
pub struct RoutesResponse {
    /// List of all available routes and their methods
    routes: Vec<RouteInfo>,
}
```

#### Documentation

Response structure for routes listing endpoint

### struct RoutesCollection

#### Definition

```rust
pub struct RoutesCollection {
    routes: Vec<RouteInfo>,
}
```

#### Documentation

Routes collection that will be populated during startup

### fn new

#### Definition

```rust
    pub fn new() -> Self {
        Self { routes: Vec::new() }
    }

    pub fn add_route(&mut self, path: String, method: String) {
    // ... function body
}
```

### fn add_route

#### Definition

```rust
    pub fn add_route(&mut self, path: String, method: String) {
        // Check if the route already exists
        if let Some(route) = self.routes.iter_mut().find(|r| r.path == path) {
    // ... function body
}
```

### fn get_routes

#### Definition

```rust
    pub fn get_routes(&self) -> Vec<RouteInfo> {
        self.routes.clone()
    }
}

/// Global singleton instance of the routes collection
/// Stores information about all registered API routes
lazy_static! {
    // ... function body
}
```

### fn collect_routes

#### Definition

```rust
pub fn collect_routes(rocket: &Rocket<Build>) {
    let mut routes_collection = ROUTES_COLLECTION.lock().unwrap();
```

### fn routes_ui

#### Definition

```rust
pub fn routes_ui() -> content::RawHtml<String> {
    let routes_collection = ROUTES_COLLECTION.lock().unwrap();
```

#### Documentation

Routes listing endpoint providing HTML representation of routes

