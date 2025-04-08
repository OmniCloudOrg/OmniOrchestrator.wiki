# app_definitions (src/backup/coordinator)

Path: `src/backup/coordinator/app_definitions.rs`

## Table of Contents

* [async fn backup_app_definitions](#async-fn-backup_app_definitions)

## Public Items

### async fn backup_app_definitions

#### Definition

```rust
pub async fn backup_app_definitions(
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

Backup Application Definitions

