# mod (src/config)

Path: `src/config/mod.rs`

## Table of Contents

* [struct ServerConfig](#serverconfig)
* [item port:](#port:)
* [item address:](#address:)
* [item highlight_sql:](#highlight_sql:)
* [item instances:](#instances:)
* [struct Instance](#instance)
* [item port:](#port:)
* [item address:](#address:)
* [enum ConfigError](#configerror)
* [item static](#static)
* [fn read](#read)
* [fn write](#write)
* [fn write_default](#write_default)

## Public Items

### item port:

The port number on which the server will listen

```rust
    pub port: u16,
    
    pub address: String,
    
```

### item address:

The IP address to which the server will bind

```rust
    pub address: String,
    
    pub highlight_sql: bool,
    
```

### item highlight_sql:

Whether to apply syntax highlighting to SQL logs

```rust
    pub highlight_sql: bool,
    
    pub instances: Vec<Instance>,
}

```

### item instances:

List of other server instances in the cluster

```rust
    pub instances: Vec<Instance>,
}

```

### item port:

The port number on which the instance is listening

```rust
    pub port: u16,
    
    pub address: String,
}

```

### item address:

The hostname or IP address of the instance

```rust
    pub address: String,
}

```

### fn read

Reads the server configuration from the config file.Attempts to load the configuration from "config.json" in the currentdirectory. If the file doesn't exist or can't be read, it creates a newconfiguration file with default values and returns those defaults.# Returns* `Ok(ServerConfig)` - Successfully loaded or created configuration* `Err(ConfigError)` - Failed to parse existing configuration# Error Handling- If the file doesn't exist, creates a default configuration- If the file exists but can't be parsed, returns a ParseError

```rust
    pub fn read() -> Result<Self, ConfigError> {
        let config_path = "config.json";
```

### fn write

Writes the current configuration to the config file.Serializes the configuration to JSON and writes it to "config.json"in the current directory. This allows configuration changes to persistacross server restarts.# Returns* `Ok(())` - Successfully wrote configuration to file* `Err(ConfigError)` - Failed to serialize or write configuration# Error Handling- Returns ParseError if serialization to JSON fails- Returns FailedToWrite if writing to the file fails

```rust
    pub fn write(&self) -> Result<(), ConfigError> {
        let config_path = "config.json";
```

### fn write_default

Creates and writes a default configuration to the config file.This is a convenience method that creates a ServerConfig with defaultvalues and writes it to the configuration file. It's typically usedwhen no configuration file exists yet.# Returns* `Ok(())` - Successfully wrote default configuration to file* `Err(ConfigError)` - Failed to write default configuration

```rust
    pub fn write_default() -> Result<(), ConfigError> {
        let config = ServerConfig::default();
```

## All Public Items

### struct ServerConfig

```rust
pub struct ServerConfig {
    pub port: u16,
    
    pub address: String,
    
    pub highlight_sql: bool,
    
    pub instances: Vec<Instance>,
}
```

### item port:

```rust
    pub port: u16,
    
    pub address: String,
    
```

### item address:

```rust
    pub address: String,
    
    pub highlight_sql: bool,
    
```

### item highlight_sql:

```rust
    pub highlight_sql: bool,
    
    pub instances: Vec<Instance>,
}

```

### item instances:

```rust
    pub instances: Vec<Instance>,
}

```

### struct Instance

```rust
pub struct Instance {
    pub port: u16,
    
    pub address: String,
}
```

### item port:

```rust
    pub port: u16,
    
    pub address: String,
}

```

### item address:

```rust
    pub address: String,
}

```

### enum ConfigError

```rust
pub enum ConfigError {
    FileNotFound,
    
    FailedToWrite,
    
    ParseError,
}
```

### item static

```rust
    pub static ref SERVER_CONFIG: Arc<ServerConfig> =
        Arc::new(ServerConfig::read().expect("Failed to initalize server config"));
```

### fn read

```rust
    pub fn read() -> Result<Self, ConfigError> {
        let config_path = "config.json";
```

### fn write

```rust
    pub fn write(&self) -> Result<(), ConfigError> {
        let config_path = "config.json";
```

### fn write_default

```rust
    pub fn write_default() -> Result<(), ConfigError> {
        let config = ServerConfig::default();
```

