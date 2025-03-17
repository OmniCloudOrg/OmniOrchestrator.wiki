# mod (src/config)

Path: `src/config/mod.rs`

## Table of Contents

* [struct ServerConfig](#serverconfig)
* [struct Instance](#instance)
* [enum ConfigError](#configerror)
* [fn read](#read)
* [fn write](#write)
* [fn write_default](#write_default)

## Public Items

### struct ServerConfig

```rust
pub struct ServerConfig {
    /// The port number on which the server will listen
    pub port: u16,
    
    /// The IP address to which the server will bind
    pub address: String,
    
    /// Whether to apply syntax highlighting to SQL logs
    pub highlight_sql: bool,
    
    /// List of other server instances in the cluster
    pub instances: Vec<Instance>,
}
```

#### Fields/Variants

* `port: u16` - The port number on which the server will listen
* `address: String` - The IP address to which the server will bind
* `highlight_sql: bool` - Whether to apply syntax highlighting to SQL logs
* `instances: Vec<Instance>` - List of other server instances in the cluster

### struct Instance

```rust
pub struct Instance {
    /// The port number on which the instance is listening
    pub port: u16,
    
    /// The hostname or IP address of the instance
    pub address: String,
}
```

#### Fields/Variants

* `port: u16` - The port number on which the instance is listening
* `address: String` - The hostname or IP address of the instance

### enum ConfigError

```rust
pub enum ConfigError {
    /// Indicates that the configuration file could not be found
    FileNotFound,
    
    /// Indicates that writing to the configuration file failed
    FailedToWrite,
    
    /// Indicates that parsing the configuration file content failed
    ParseError,
}
```

#### Fields/Variants

* `FileNotFound` - Indicates that the configuration file could not be found
* `FailedToWrite` - Indicates that writing to the configuration file failed
* `ParseError` - Indicates that parsing the configuration file content failed

### fn read

Reads the server configuration from the config file.

Attempts to load the configuration from "config.json" in the current
directory. If the file doesn't exist or can't be read, it creates a new
configuration file with default values and returns those defaults.

# Returns

* `Ok(ServerConfig)` - Successfully loaded or created configuration

* `Err(ConfigError)` - Failed to parse existing configuration

# Error Handling

- If the file doesn't exist, creates a default configuration
- If the file exists but can't be parsed, returns a ParseError

```rust
    pub fn read() -> Result<Self, ConfigError> {
    // ... implementation
}
```

### fn write

Writes the current configuration to the config file.

Serializes the configuration to JSON and writes it to "config.json"
in the current directory. This allows configuration changes to persist
across server restarts.

# Returns

* `Ok(())` - Successfully wrote configuration to file

* `Err(ConfigError)` - Failed to serialize or write configuration

# Error Handling

- Returns ParseError if serialization to JSON fails
- Returns FailedToWrite if writing to the file fails

```rust
    pub fn write(&self) -> Result<(), ConfigError> {
    // ... implementation
}
```

### fn write_default

Creates and writes a default configuration to the config file.

This is a convenience method that creates a ServerConfig with default
values and writes it to the configuration file. It's typically used
when no configuration file exists yet.

# Returns

* `Ok(())` - Successfully wrote default configuration to file

* `Err(ConfigError)` - Failed to write default configuration

```rust
    pub fn write_default() -> Result<(), ConfigError> {
    // ... implementation
}
```

