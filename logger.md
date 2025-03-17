# logger (src)

Path: `src/logger.rs`

## Table of Contents

* [struct DynamicLogger](#struct-DynamicLogger)
* [fn new](#fn-new)
* [fn write_to_file](#fn-write_to_file)
* [fn write_to_stdout](#fn-write_to_stdout)

## Public Items

### struct DynamicLogger

#### Definition

```rust
pub struct DynamicLogger {
    pub writer: Arc<Mutex<Box<dyn Write + Send>>>,
}
```

### fn new

#### Definition

```rust
    pub fn new() -> Self {
        Self {
    // ... function body
}
```

### fn write_to_file

#### Definition

```rust
    pub fn write_to_file(&self, file_path: &str) {
        let file = OpenOptions::new()
            .create(true)
            .append(true)
            .open(file_path)
            .expect("Failed to open log file");
```

### fn write_to_stdout

#### Definition

```rust
    pub fn write_to_stdout(&self) {
        *self.writer.lock() = Box::new(io::stdout());
```

