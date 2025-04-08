# manifest (src/backup/coordinator)

Path: `src/backup/coordinator/manifest.rs`

## Table of Contents

* [fn create_backup_manifest](#fn-create_backup_manifest)

## Public Items

### fn create_backup_manifest

#### Definition

```rust
pub fn create_backup_manifest(backup: &Backup, backup_dir: &Path) -> Result<()> {
    // Create the manifest structure
    let manifest = json!({
    // ... function body
}
```

#### Documentation

Create the backup manifest file

