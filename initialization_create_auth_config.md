# create_auth_config (src/initialization)

Path: `src/initialization/create_auth_config.rs`

## Table of Contents

* [fn create_auth_config](#fn-create_auth_config)

## Public Items

### fn create_auth_config

#### Definition

```rust
pub fn create_auth_config() -> AuthConfig {
    AuthConfig {
    // ... function body
}
```

#### Documentation

Constructs the authentication configuration from environment variables.  - Loads the JWT secret and token expiry hours from environment variables. - Panics if `JWT_SECRET` is not set or if `TOKEN_EXPIRY_HOURS` is invalid. 

##### Returns

Returns an `AuthConfig` struct with the loaded values.

