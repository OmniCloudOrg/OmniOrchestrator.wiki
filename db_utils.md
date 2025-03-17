# utils (src/db)

Path: `src/db/utils.rs`

## Table of Contents

* [fn split_sql_statements](#split_sql_statements)

## Public Items

### fn split_sql_statements

Split SQL into individual statements while handling edge cases

```rust
pub fn split_sql_statements(sql: &str) -> Vec<String> {
    let mut statements = Vec::new();
    let mut current_statement = String::new();
    let mut in_string = false;
    let mut in_comment = false;
    let mut delimiter = ';';

    for line in sql.lines() {
        let trimmed = line.trim();

        // Skip empty lines
        if trimmed.is_empty() {
            continue;
        }

        // Handle DELIMITER changes (common in MySQL scripts)
    // ... implementation
}
```

