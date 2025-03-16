# mod (src/config)

Path: `src/config/mod.rs`

## Table of Contents

* [struct ServerConfig ](#struct-ServerConfig-)
* [struct Instance ](#struct-Instance-)
* [enum ConfigError ](#enum-ConfigError-)

# Public Items

## struct ServerConfig 

```rust
pub struct ServerConfig {
```

Configuration for the OmniOrchestrator server application.
///
This structure defines all the configurable parameters for the server,
including network settings and behavior options. It supports serialization 
to and deserialization from JSON for persistent configuration.
///
The configuration can be loaded from a file or generated with default
values if no configuration file exists.
#[derive(Debug, Clone, Serialize, Deserialize)]

## struct Instance 

```rust
pub struct Instance {
```

Represents an instance of the server in the cluster.
///
This structure contains the network location information for a server
instance that is part of the OmniOrchestrator cluster. It's used for
peer discovery and communication between cluster nodes.
#[derive(Debug, Clone, Serialize, Deserialize)]

## enum ConfigError 

```rust
pub enum ConfigError {
```

Possible errors that can occur during configuration operations.
///
This enum represents the various error conditions that might arise
when reading from or writing to the configuration file.
#[derive(Debug, Clone, Serialize, Deserialize)]

