# network (src/backup/coordinator)

Path: `src/backup/coordinator/network.rs`

## Table of Contents

* [async fn backup_network_config](#async-fn-backup_network_config)

## Public Items

### async fn backup_network_config

#### Definition

```rust
pub async fn backup_network_config(
    backup: &Backup,
    node: &EnvironmentNode,
    backup_dir: &Path,
    network_client: Arc<NetworkClient>,
    backup_jobs: Arc<Mutex<Vec<BackupJobStatus>>>,
    status_tx: mpsc::Sender<BackupJobStatus>,
) -> Result<()> {
    // ... function body
}
```

#### Documentation

Backup Network Configuration

