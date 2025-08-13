# logging (src)

Path: `src/logging.rs`

## Table of Contents

* [fn print_banner](#fn-print_banner)

## Public Items

### fn print_banner

#### Definition

```rust
pub fn print_banner(title: &str, color: fn(&str) -> colored::ColoredString) {
    let border = "╔═══════════════════════════════════════════════════════════════╗";
```

