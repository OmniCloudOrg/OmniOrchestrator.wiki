# tables (src/db/v1)

Path: `src/db/v1/tables.rs`

## Public Items

* `pub struct User `
* `pub struct App `
* `pub struct Org `
* `pub struct Region `
* `pub struct Role `
* `pub struct Permission `
* `pub struct Build `
* `pub struct Deployment `
* `pub struct Instance `
* `pub struct AuditLog `

## Public API Reference

### struct User {
    pub id: i64,
    pub name: Strin...

```rust
pub struct User { ... }
```

### struct App {
    pub id: i64,
    pub name: String...

```rust
pub struct App { ... }
```

### struct Org {
    pub id: i64,
    pub name: String...

```rust
pub struct Org { ... }
```

### struct Region {
    pub id: i64,
    pub name: Str...

```rust
pub struct Region { ... }
```

### struct Role {
    pub id: i64,
    pub name: Strin...

```rust
pub struct Role { ... }
```

### struct Permission {
    pub id: i64,
    pub name:...

```rust
pub struct Permission { ... }
```

### struct Build {
    pub id: i64,
    pub app_id: i6...

```rust
pub struct Build { ... }
```

### struct Deployment {
    pub id: i64,
    pub statu...

```rust
pub struct Deployment { ... }
```

### struct Instance {
    pub id: i64,
    pub app_id:...

```rust
pub struct Instance { ... }
```

### struct AuditLog {
    pub id: i64,
    pub org_id:...

```rust
pub struct AuditLog { ... }
```

