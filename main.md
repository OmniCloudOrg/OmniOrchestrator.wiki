# main (src)

Path: `src/main.rs`

## Table of Contents

* [struct CORS](#struct-CORS)
* [async fn discover_peers](#async-fn-discover_peers)

## Public Items

### struct CORS

#### Definition

```rust
pub struct CORS;
```

### async fn discover_peers

#### Definition

```rust
    pub async fn discover_peers(&self, config: &ServerConfig, my_port: u16) -> Result<()> {
        let client = Client::new();
```

#### Documentation

Discovers and connects to peer nodes in the cluster 

##### Arguments

* `config` - Server configuration containing instance information
* `my_port` - Current node's port to avoid self-connection
 

##### Returns

 Result indicating success or failure of the discovery process

