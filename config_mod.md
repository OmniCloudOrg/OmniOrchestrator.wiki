# mod (src/config)

Path: `src/config/mod.rs`

## Table of Contents

* [fn read](#read)
* [fn write](#write)
* [fn write_default](#write_default)

## Public Items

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
        let config_path = "config.json";
        let config_content = match std::fs::read_to_string(config_path) {
            Ok(content) => content,
            Err(_) => {
                // If file doesn't exist, create a default configuration
                Self::write_default().expect("Failed to write default config");
                return Ok(ServerConfig::default());
            }
        };
        
        // Parse the configuration from JSON
        let config: ServerConfig = match serde_json::from_str(&config_content) {
            Ok(config) => config,
            Err(_) => return Err(ConfigError::ParseError),
        };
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
        let config_path = "config.json";
        
        // Serialize the configuration to pretty-printed JSON
        let config_content = match serde_json::to_string_pretty(&self) {
            Ok(content) => content,
            Err(_) => return Err(ConfigError::ParseError),
        };
        
        // Write the JSON to the configuration file
        match std::fs::write(config_path, config_content) {
            Ok(_) => Ok(()),
            Err(_) => Err(ConfigError::FailedToWrite),
        }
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
        let config = ServerConfig::default();
        config.write()
    }
```

