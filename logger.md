# logger (src)

Path: `src/logger.rs`

## Table of Contents

* [item static](#static)
* [struct DynamicLogger](#dynamiclogger)
* [item writer:](#writer:)
* [fn new](#new)
* [fn write_to_file](#write_to_file)
* [fn write_to_stdout](#write_to_stdout)

## Public Items

## All Public Items

### item static

```rust
    pub static ref LOGGER: DynamicLogger = DynamicLogger::new();
```

### struct DynamicLogger

```rust
pub struct DynamicLogger {
    pub writer: Arc<Mutex<Box<dyn Write + Send>>>,
}
```

### item writer:

```rust
    pub writer: Arc<Mutex<Box<dyn Write + Send>>>,
}

impl Default for DynamicLogger {
    // ... implementation
}
```

### fn new

```rust
    pub fn new() -> Self {
        Self {
    // ... implementation
}
```

### fn write_to_file

```rust
    pub fn write_to_file(&self, file_path: &str) {
        let file = OpenOptions::new()
            .create(true)
            .append(true)
            .open(file_path)
            .expect("Failed to open log file");
```

### fn write_to_stdout

```rust
    pub fn write_to_stdout(&self) {
        *self.writer.lock() = Box::new(io::stdout());
```

