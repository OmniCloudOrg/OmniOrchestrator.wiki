# main (src)

Path: `src/main.rs`

## Table of Contents

* [async fn discover_peers](#discover_peers)

## Public Items

### async fn discover_peers

Discovers and connects to peer nodes in the cluster# Arguments* `config` - Server configuration containing instance information* `my_port` - Current node's port to avoid self-connection# ReturnsResult indicating success or failure of the discovery process

```rust
    pub async fn discover_peers(&self, config: &ServerConfig, my_port: u16) -> Result<()> {
        let client = Client::new();
```

## All Public Items

### async fn discover_peers

```rust
    pub async fn discover_peers(&self, config: &ServerConfig, my_port: u16) -> Result<()> {
        let client = Client::new();
```

