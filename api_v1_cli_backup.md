# backup (src/api/v1/cli)

Path: `src/api/v1/cli/backup.rs`

## Table of Contents

* [async fn list_backups](#async-fn-list_backups)

## Public Items

### async fn list_backups

#### Definition

```rust
pub async fn list_backups(pool: &State<sqlx::Pool<MySql>>, app_id: &str, page: Option<i64>, page_size: Option<i64>) -> Json<Vec<Backup>> {
    let app_id = app_id.parse::<i64>().unwrap_or(0);
    let page = page.unwrap_or(1);
    let page_size = page_size.unwrap_or(10);
    let backups = db::backup::list_backups_paginated(pool, app_id, page, page_size).await.unwrap_or_else(|_| vec![]);

    Json(backups)
}

    // ... function body
}
```

#### Documentation

List all backups

