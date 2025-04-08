# system_core (src/backup/coordinator)

Path: `src/backup/coordinator/system_core.rs`

## Table of Contents

* [async fn backup_system_core](#async-fn-backup_system_core)

## Public Items

### async fn backup_system_core

#### Definition

```rust
pub async fn backup_system_core(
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

Backup System Core from master node

