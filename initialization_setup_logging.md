# setup_logging (src/initialization)

Path: `src/initialization/setup_logging.rs`

## Table of Contents

* [async fn setup_logging](#async-fn-setup_logging)

## Public Items

### async fn setup_logging

#### Definition

```rust
pub async fn setup_logging() {
    Builder::new()
        .filter_level(log::LevelFilter::Info)
        .format(|buf, record| {
    // ... function body
}
```

#### Documentation

Initializes the global logger for the application.  Sets up colored output, info-level filtering, and a custom format for log messages. This should be called once at startup before any logging occurs. 

##### Example

```rust setup_logging().await; ```

