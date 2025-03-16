# mod (src/config)

Path: `src/config/mod.rs`

## Table of Contents

* [fn read](#read)
* [fn write](#write)
* [fn write_default](#write_default)


## Public Items

### item port

```rust
    pub port: u16,
    pub port: u16,
    pub address: String,
    pub highlight_sql: bool,
    pub instances: Vec<Instance>,
}
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Instance {
    pub port: u16,
    pub address: String,
}
impl Default for ServerConfig {
    fn default() -> Self {
        Self {
            port: 8000,
            address: "127.0.0.1".to_string(),
            highlight_sql: true,
            instances: vec![Instance {
                port: 8000,
                address: "example.com".to_string(),
            }],
        }
    }
```

The port number on which the server will listen

The IP address to which the server will bind

Whether to apply syntax highlighting to SQL logs

List of other server instances in the cluster

Represents an instance of the server in the cluster.

This structure contains the network location information for a server
instance that is part of the OmniOrchestrator cluster. It's used for
peer discovery and communication between cluster nodes.
The port number on which the instance is listening

The hostname or IP address of the instance

Default implementation for ServerConfig.

Provides reasonable default values for a server configuration to be
used when no custom configuration is provided or when initializing
a new configuration file.


### fn read

```rust
    pub fn read() -> Result<Self, ConfigError> {...}
```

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



Creates and writes a default configuration to the config file.

This is a convenience method that creates a ServerConfig with default
values and writes it to the configuration file. It's typically used
when no configuration file exists yet.

# Returns

* `Ok(())` - Successfully wrote default configuration to file
* `Err(ConfigError)` - Failed to write default configuration


