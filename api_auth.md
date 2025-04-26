# auth (src/api)

Path: `src/api/auth.rs`

## Table of Contents

* [struct User](#struct-User)
* [struct Claims](#struct-Claims)
* [struct LoginRequest](#struct-LoginRequest)
* [struct AuthConfig](#struct-AuthConfig)

## Public Items

### struct User

#### Definition

```rust
pub struct User {
    pub id: i64,
    pub email: String,
    pub name: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub org_id: Option<i64>,
    #[serde(skip_serializing_if = "Vec::is_empty", default)]
    pub roles: Vec<String>,
    // Add other fields you need
}
```

### struct Claims

#### Definition

```rust
pub struct Claims {
    pub sub: String,         // Subject (user ID)
    pub exp: usize,          // Expiration time
    pub iat: usize,          // Issued at
    pub user_data: User,     // User data embedded in token
}
```

### struct LoginRequest

#### Definition

```rust
pub struct LoginRequest {
    pub email: String,
    pub password: String,
}
```

### struct AuthConfig

#### Definition

```rust
pub struct AuthConfig {
    pub jwt_secret: String,
    pub token_expiry_hours: i64,
}
```

