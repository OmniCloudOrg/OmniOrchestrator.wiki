# mod (src/schemas/v1/api/logging)

Path: `src/schemas/v1/api/logging/mod.rs`

## Table of Contents

* [enum LogLevel](#enum-LogLevel)
* [struct LogEntry](#struct-LogEntry)
* [struct LogResponse](#struct-LogResponse)
* [struct Pagination](#struct-Pagination)
* [struct BulkLogInsert](#struct-BulkLogInsert)
* [async fn init_clickhouse_db](#async-fn-init_clickhouse_db)
* [async fn list_logs](#async-fn-list_logs)
* [async fn list_platform_logs](#async-fn-list_platform_logs)
* [async fn list_org_logs](#async-fn-list_org_logs)
* [async fn list_app_logs](#async-fn-list_app_logs)
* [async fn list_instance_logs](#async-fn-list_instance_logs)
* [async fn get_error_stats](#async-fn-get_error_stats)
* [async fn insert_logs](#async-fn-insert_logs)
* [fn routes](#fn-routes)

## Public Items

### enum LogLevel

#### Definition

```rust
pub enum LogLevel {
    Debug,
    Info,
    Warn,
    Error,
    Fatal,
}
```

### struct LogEntry

#### Definition

```rust
pub struct LogEntry {
    pub log_id: Option<String>,         // Optional, will generate if missing
    pub timestamp: DateTime<Utc>,
    pub platform_id: String,
    pub org_id: String,
    pub app_id: String,
    pub instance_id: String,
    pub level: LogLevel,
    pub message: String,
    pub context: serde_json::Value,    // Structured JSON context
}
```

### struct LogResponse

#### Definition

```rust
pub struct LogResponse {
    pub log_id: String,
    pub timestamp: DateTime<Utc>,
    pub platform_id: String,
    pub org_id: String,
    pub app_id: String,
    pub instance_id: String,
    pub level: String,               // String for API response
    pub message: String,
    pub context: serde_json::Value,  // Structured JSON context
}
```

### struct Pagination

#### Definition

```rust
pub struct Pagination {
    pub page: i64,
    pub per_page: i64,
    pub total_count: i64,
    pub total_pages: i64,
}
```

### struct BulkLogInsert

#### Definition

```rust
pub struct BulkLogInsert {
    pub logs: Vec<LogEntry>,
}
```

### async fn init_clickhouse_db

#### Definition

```rust
pub async fn init_clickhouse_db(client: &Client, schema_path: &str) -> Result<(), clickhouse::error::Error> {
    // Read the SQL schema file
    let schema_sql = match fs::read_to_string(schema_path) {
        Ok(content) => content,
        Err(e) => {
            eprintln!("Failed to read schema file: {}", e);
            return Err(clickhouse::error::Error::Custom(format!("Failed to read schema file: {}", e)));
        }
    };
    
    // Split the SQL statements and execute them
    for statement in schema_sql.split(';') {
        let stmt = statement.trim();
        if !stmt.is_empty() {
            client.query(stmt).execute().await?;
        }
    }
    
    Ok(())
}

    // ... function definition continues
    // ... function body
}
```

### async fn list_logs

#### Definition

```rust
pub async fn list_logs(
    page: Option<i64>,
    per_page: Option<i64>,
    platform_id: Option<String>,
    org_id: Option<String>,
    app_id: Option<String>,
    instance_id: Option<String>,
    level: Option<String>,
    start_time: Option<String>,
    end_time: Option<String>,
    search: Option<String>,
    clickhouse: &State<Client>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // Default pagination values
    let page = page.unwrap_or(1);
    let per_page = per_page.unwrap_or(50);
    
    if page < 1 || per_page < 1 || per_page > 1000 {
        return Err((
            Status::BadRequest,
            Json(json!({
    // ... function body
}
```

### async fn list_platform_logs

#### Definition

```rust
pub async fn list_platform_logs(
    platform_id: String,
    page: Option<i64>,
    per_page: Option<i64>,
    level: Option<String>,
    start_time: Option<String>,
    end_time: Option<String>,
    search: Option<String>,
    clickhouse: &State<Client>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    list_logs(
        page,
        per_page,
        Some(platform_id),
        None,
        None,
        None,
        level,
        start_time,
        end_time,
        search,
    // ... function definition continues
    // ... function body
}
```

### async fn list_org_logs

#### Definition

```rust
pub async fn list_org_logs(
    org_id: String,
    page: Option<i64>,
    per_page: Option<i64>,
    platform_id: Option<String>,
    level: Option<String>,
    start_time: Option<String>,
    end_time: Option<String>,
    search: Option<String>,
    clickhouse: &State<Client>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    list_logs(
        page,
        per_page,
        platform_id,
        Some(org_id),
        None,
        None,
        level,
        start_time,
        end_time,
    // ... function definition continues
    // ... function body
}
```

### async fn list_app_logs

#### Definition

```rust
pub async fn list_app_logs(
    app_id: String,
    page: Option<i64>,
    per_page: Option<i64>,
    platform_id: Option<String>,
    org_id: Option<String>,
    level: Option<String>,
    start_time: Option<String>,
    end_time: Option<String>,
    search: Option<String>,
    clickhouse: &State<Client>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    list_logs(
        page,
        per_page,
        platform_id,
        org_id,
        Some(app_id),
        None,
        level,
        start_time,
    // ... function definition continues
    // ... function body
}
```

### async fn list_instance_logs

#### Definition

```rust
pub async fn list_instance_logs(
    instance_id: String,
    page: Option<i64>,
    per_page: Option<i64>,
    platform_id: Option<String>,
    org_id: Option<String>,
    app_id: Option<String>,
    level: Option<String>,
    start_time: Option<String>,
    end_time: Option<String>,
    search: Option<String>,
    clickhouse: &State<Client>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    list_logs(
        page,
        per_page,
        platform_id,
        org_id,
        app_id,
        Some(instance_id),
        level,
    // ... function definition continues
    // ... function body
}
```

### async fn get_error_stats

#### Definition

```rust
pub async fn get_error_stats(
    start_date: Option<String>,
    end_date: Option<String>,
    platform_id: Option<String>,
    org_id: Option<String>,
    app_id: Option<String>,
    clickhouse: &State<Client>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    // Build query conditions
    let mut conditions = Vec::new();
    
    if let Some(sd) = start_date {
        conditions.push(format!("event_date >= toDate('{}')", sd));
    }
    
    if let Some(ed) = end_date {
        conditions.push(format!("event_date <= toDate('{}')", ed));
    }
    
    if let Some(pid) = platform_id {
        conditions.push(format!("platform_id = '{}'", pid.replace('\'', "''")));
    // ... function body
}
```

### async fn insert_logs

#### Definition

```rust
pub async fn insert_logs(
    log_batch: Json<BulkLogInsert>,
    clickhouse: &State<Client>,
) -> Result<Json<Value>, (Status, Json<Value>)> {
    let logs = log_batch.into_inner().logs;
    
    if logs.is_empty() {
        return Ok(Json(json!({
            "status": "success",
            "message": "No logs to insert",
            "count": 0
        })));
    }
    
    // FIX: Use individual inserts instead of tuples to avoid the Row trait limitation
    let mut inserted_count = 0;
    
    // Start a transaction
    let _tx = clickhouse.query("BEGIN TRANSACTION").execute().await;
    
    for mut log in logs {
    // ... function body
}
```

### fn routes

#### Definition

```rust
pub fn routes() -> Vec<rocket::Route> {
    routes![
        list_logs,
        list_platform_logs,
        list_org_logs,
        list_app_logs,
        list_instance_logs,
        get_error_stats,
        insert_logs
    ]
    // ... function body
}
```

