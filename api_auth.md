# auth (src/api)

Path: `src/api/auth.rs`

## Table of Contents

* [struct Claims](#struct-Claims)
* [struct LoginRequest](#struct-LoginRequest)
* [struct AuthConfig](#struct-AuthConfig)

## Public Items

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

