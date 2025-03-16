# config_mod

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

This structure defines all the configurable parameters for the server,
including network settings and behavior options. It supports serialization 
to and deserialization from JSON for persistent configuration.

The configuration can be loaded from a file or generated with default
values if no configuration file exists.

Configuration for the OmniOrchestrator server application.

This structure defines all the configurable parameters for the server,
including network settings and behavior options. It supports serialization 
to and deserialization from JSON for persistent configuration.

The configuration can be loaded from a file or generated with default
values if no configuration file exists.

## struct Instance 

```rust
pub struct Instance {
```

Configuration for the OmniOrchestrator server application.

This structure defines all the configurable parameters for the server,
including network settings and behavior options. It supports serialization 
to and deserialization from JSON for persistent configuration.

The configuration can be loaded from a file or generated with default
values if no configuration file exists.
    The port number on which the server will listen
    The IP address to which the server will bind
    Whether to apply syntax highlighting to SQL logs
    List of other server instances in the cluster
Represents an instance of the server in the cluster.

This structure contains the network location information for a server
instance that is part of the OmniOrchestrator cluster. It's used for
peer discovery and communication between cluster nodes.

Configuration for the OmniOrchestrator server application.

This structure defines all the configurable parameters for the server,
including network settings and behavior options. It supports serialization 
to and deserialization from JSON for persistent configuration.

The configuration can be loaded from a file or generated with default
values if no configuration file exists.
    The port number on which the server will listen
    The IP address to which the server will bind
    Whether to apply syntax highlighting to SQL logs
    List of other server instances in the cluster
Represents an instance of the server in the cluster.

This structure contains the network location information for a server
instance that is part of the OmniOrchestrator cluster. It's used for
peer discovery and communication between cluster nodes.

## enum ConfigError 

```rust
pub enum ConfigError {
```

Configuration for the OmniOrchestrator server application.

This structure defines all the configurable parameters for the server,
including network settings and behavior options. It supports serialization 
to and deserialization from JSON for persistent configuration.

The configuration can be loaded from a file or generated with default
values if no configuration file exists.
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
Possible errors that can occur during configuration operations.

This enum represents the various error conditions that might arise
when reading from or writing to the configuration file.

Configuration for the OmniOrchestrator server application.

This structure defines all the configurable parameters for the server,
including network settings and behavior options. It supports serialization 
to and deserialization from JSON for persistent configuration.

The configuration can be loaded from a file or generated with default
values if no configuration file exists.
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
Possible errors that can occur during configuration operations.

This enum represents the various error conditions that might arise
when reading from or writing to the configuration file.

