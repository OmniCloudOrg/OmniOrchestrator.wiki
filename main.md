# main (src)

Path: `src/main.rs`

## Table of Contents

* [async fn discover_peers](#discover_peers)

## Public Items

### async fn discover_peers

Discovers and connects to peer nodes in the cluster

# Arguments

* `config` - Server configuration containing instance information
* `my_port` - Current node's port to avoid self-connection

# Returns

Result indicating success or failure of the discovery process

```rust
    pub async fn discover_peers(&self, config: &ServerConfig, my_port: u16) -> Result<()> {
        let client = Client::new();

        for instance in &config.instances {
            let string = format!("{:#?}", instance);
            println!("discovered: {}", string.blue().bold());
            if instance.port == my_port {
                continue;
            }

            let node_address: Arc<str> = format!("{}:{}", instance.address, instance.port).into();
            let node_uri = format!("{}", node_address);

            match self.connect_to_peer(&client, &node_uri.clone()).await {
                Ok(_) => log::info!("Successfully connected to peer: {}", node_uri),
                Err(e) => {
    // ... implementation
}
```

