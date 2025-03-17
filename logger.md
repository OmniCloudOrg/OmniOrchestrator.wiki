# logger (src)

Path: `src/logger.rs`

## Table of Contents

* [struct DynamicLogger](#dynamiclogger)
* [fn new](#new)
* [fn write_to_file](#write_to_file)
* [fn write_to_stdout](#write_to_stdout)

## Public Items

### struct DynamicLogger

```rust
pub struct DynamicLogger {
    pub writer: Arc<Mutex<Box<dyn Write + Send>>>,
}
```

#### Fields/Variants

* `writer: Arc<Mutex<Box<dyn Write + Send>>>`

### fn new

```rust
    pub fn new() -> Self {
    // ... implementation
}
```

### fn write_to_file

```rust
    pub fn write_to_file(&self, file_path: &str) {
    // ... implementation
}
```

### fn write_to_stdout

```rust
    pub fn write_to_stdout(&self) {
    // ... implementation
}
```

