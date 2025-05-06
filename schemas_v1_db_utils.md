# utils (src/schemas/v1/db)

Path: `src/schemas/v1/db/utils.rs`

## Table of Contents

* [fn split_sql_statements](#fn-split_sql_statements)

## Public Items

### fn split_sql_statements

#### Definition

```rust
pub fn split_sql_statements(sql: &str) -> Vec<String> {
    let mut statements = Vec::new();
```

#### Documentation

Split SQL into individual statements while handling edge cases

