# mod (src/config)

Path: `src/config/mod.rs`

## Public API

### item

The port number on which the server will listen


```rust
pub port: u16,
```

### item

The IP address to which the server will bind


```rust
pub address: String,
```

### item

Whether to apply syntax highlighting to SQL logs


```rust
pub highlight_sql: bool,
```

### item

List of other server instances in the cluster


```rust
pub instances: Vec<Instance>,
```

### item

The port number on which the instance is listening


```rust
pub port: u16,
```

### item

The hostname or IP address of the instance


```rust
pub address: String,
```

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
```

