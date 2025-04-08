# volume_data (src/backup/coordinator)

Path: `src/backup/coordinator/volume_data.rs`

## Table of Contents

* [async fn backup_volume_data](#async-fn-backup_volume_data)

## Public Items

### async fn backup_volume_data

#### Definition

```rust
pub async fn backup_volume_data(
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

Backup Volume Data

