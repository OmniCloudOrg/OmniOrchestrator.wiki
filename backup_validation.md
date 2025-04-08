# validation (src/backup)

Path: `src/backup/validation.rs`

## Table of Contents

* [struct BackupValidator](#struct-BackupValidator)
* [fn new](#fn-new)
* [fn validate_backup](#fn-validate_backup)
* [fn deep_validate_isos](#fn-deep_validate_isos)
* [fn verify_backup_completeness](#fn-verify_backup_completeness)

## Public Items

### struct BackupValidator

#### Definition

```rust
pub struct BackupValidator {
    iso_manager: IsoManager,
}
```

#### Documentation

Provides validation capabilities for backups

### fn new

#### Definition

```rust
    pub fn new(temp_dir: impl Into<PathBuf>) -> Self {
        Self {
    // ... function body
}
```

#### Documentation

Create a new BackupValidator instance

### fn validate_backup

#### Definition

```rust
    pub fn validate_backup(&self, backup: &mut Backup, backup_dir: Option<String>) -> Result<bool> {
        info!("Validating backup: {}", backup.name);
```

#### Documentation

Validate an existing backup

### fn deep_validate_isos

#### Definition

```rust
    pub fn deep_validate_isos(&self, backup: &mut Backup, backup_dir: Option<String>) -> Result<bool> {
        info!("Performing deep validation of ISOs for backup: {}", backup.name);
```

#### Documentation

Perform deep validation of all ISO files

### fn verify_backup_completeness

#### Definition

```rust
    pub fn verify_backup_completeness(&self, backup: &Backup) -> Result<bool> {
        info!("Verifying backup completeness: {}", backup.name);
```

#### Documentation

Verify that all required components are present in the backup

