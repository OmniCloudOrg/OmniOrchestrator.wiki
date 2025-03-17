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
```

## All Public Items

### fn split_sql_statements

```rust
pub fn split_sql_statements(sql: &str) -> Vec<String> {
    let mut statements = Vec::new();
```

