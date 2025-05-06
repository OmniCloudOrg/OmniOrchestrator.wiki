# backup (src/schemas/v1/db/queries)

Path: `src/schemas/v1/db/queries/backup.rs`

## Table of Contents

* [async fn list_backups_paginated](#async-fn-list_backups_paginated)
* [async fn list_backups_by_app_id](#async-fn-list_backups_by_app_id)
* [async fn get_backup_by_id](#async-fn-get_backup_by_id)
* [async fn create_backup](#async-fn-create_backup)

## Public Items

### async fn list_backups_paginated

#### Definition

```rust
pub async fn list_backups_paginated(
    pool: &State<sqlx::Pool<MySql>>,
    page: i64,
    page_size: i64,
) -> Result<Vec<Backup>, sqlx::Error> {
    // ... function body
}
```

#### Documentation

Paginated backups list

### async fn list_backups_by_app_id

#### Definition

```rust
pub async fn list_backups_by_app_id(
    pool: &State<sqlx::Pool<MySql>>,
    app_id: i64,
    page: i64,
    page_size: i64,
) -> Result<Vec<Backup>, sqlx::Error> {
    // ... function body
}
```

#### Documentation

Paginated backups list by app_id

### async fn get_backup_by_id

#### Definition

```rust
pub async fn get_backup_by_id(
    pool: &State<sqlx::Pool<MySql>>,
    backup_id: i64,
) -> Result<Option<Backup>, sqlx::Error> {
    // ... function body
}
```

#### Documentation

Get a backup by ID

### async fn create_backup

#### Definition

```rust
pub async fn create_backup(
    pool: &State<sqlx::Pool<MySql>>,
    backup: &Backup,
) -> Result<Backup, sqlx::Error> {
    // ... function body
}
```

#### Documentation

Create a new backup This function creates a new app backup in the database

