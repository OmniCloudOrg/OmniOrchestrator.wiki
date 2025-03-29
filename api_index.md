# index (src/api)

Path: `src/api/index.rs`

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
        // Check if the route already exists
        if let Some(route) = self.routes.iter_mut().find(|r| r.path == path) {
            // Add method if it doesn't exist
            if !route.methods.contains(&method) {
                route.methods.push(method);
            }
        } else {
            // Add new route info
            self.routes.push(RouteInfo {
                path,
                methods: vec![method],
            });
        }
    }

    pub fn get_routes(&self) -> Vec<RouteInfo> {
    // ... function body
}
```

### fn add_route

#### Definition

```rust
    pub fn add_route(&mut self, path: String, method: String) {
        // Check if the route already exists
        if let Some(route) = self.routes.iter_mut().find(|r| r.path == path) {
            // Add method if it doesn't exist
            if !route.methods.contains(&method) {
                route.methods.push(method);
            }
        } else {
            // Add new route info
            self.routes.push(RouteInfo {
                path,
                methods: vec![method],
            });
        }
    }

    pub fn get_routes(&self) -> Vec<RouteInfo> {
        self.routes.clone()
    }
}

    // ... function definition continues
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
    static ref ROUTES_COLLECTION: Arc<Mutex<RoutesCollection>> = Arc::new(Mutex::new(RoutesCollection::new()));
}

/// Decodes any encoded characters in route paths and preserves parameter notation
fn decode_route_path(path: &str) -> String {
    let mut result = path.to_string();
    
    // Handle common Unicode escape sequences
    let replacements = [
        ("\\u003C", "<"), ("\\u003E", ">"),
        ("\\u003c", "<"), ("\\u003e", ">"),
        ("\\u0026", "&"), ("\\u0027", "'"),
        ("\\u0022", "\""), ("\\u003D", "="),
    // ... function definition continues
    // ... function body
}
```

### fn collect_routes

#### Definition

```rust
pub fn collect_routes(rocket: &Rocket<Build>) {
    let mut routes_collection = ROUTES_COLLECTION.lock().unwrap();
    
    for route in rocket.routes() {
        // Get the path and decode any escaped characters
        let path = decode_route_path(&route.uri.to_string());
        
        routes_collection.add_route(
            path,
            route.method.to_string(),
        );
    }
}

/// Routes listing endpoint providing HTML representation of routes
#[get("/")]
pub fn routes_ui() -> content::RawHtml<String> {
    let routes_collection = ROUTES_COLLECTION.lock().unwrap();
    let routes = routes_collection.get_routes();
    
    // Start building the HTML for the table
    // ... function definition continues
    // ... function body
}
```

### fn routes_ui

#### Definition

```rust
pub fn routes_ui() -> content::RawHtml<String> {
    let routes_collection = ROUTES_COLLECTION.lock().unwrap();
    let routes = routes_collection.get_routes();
    
    // Start building the HTML for the table
    let mut route_rows = String::new();
    
    // First sort the routes for better presentation
    let mut sorted_routes = routes.clone();
    sorted_routes.sort_by(|a, b| a.path.cmp(&b.path));
    
    // Create table rows
    for route in sorted_routes {
        // Sort methods for consistency
        let mut methods = route.methods.clone();
        methods.sort();
        
        for method in methods {
            let method_class = method.to_lowercase();
            // Escape angle brackets in the path to prevent HTML interpretation
            let escaped_path = escape_html_in_path(&route.path);
    // ... function body
}
```

#### Documentation

Routes listing endpoint providing HTML representation of routes

