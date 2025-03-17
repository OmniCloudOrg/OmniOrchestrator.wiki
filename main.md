# main (src)

Path: `src/main.rs`

## Public API

### async fn discover_peers

Discovers and connects to peer nodes in the cluster

# Arguments

* `config` - Server configuration containing instance information
* `my_port` - Current node's port to avoid self-connection

# Returns

Result indicating success or failure of the discovery process


```rust
pub async fn discover_peers(&self, config: &ServerConfig, my_port: u16) -> Result<()> {
```

