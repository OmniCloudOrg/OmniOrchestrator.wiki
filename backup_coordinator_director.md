# director (src/backup/coordinator)

Path: `src/backup/coordinator/director.rs`

## Table of Contents

* [async fn backup_director](#async-fn-backup_director)

## Public Items

### async fn backup_director

#### Definition

```rust
pub async fn backup_director(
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

Backup Director node

