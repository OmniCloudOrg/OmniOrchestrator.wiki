# orchestrator (src/backup/coordinator)

Path: `src/backup/coordinator/orchestrator.rs`

## Table of Contents

* [async fn backup_orchestrator](#async-fn-backup_orchestrator)

## Public Items

### async fn backup_orchestrator

#### Definition

```rust
pub async fn backup_orchestrator(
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

Backup Orchestrator node

