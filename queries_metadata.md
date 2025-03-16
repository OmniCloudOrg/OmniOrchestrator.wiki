# queries_metadata

Path: `src/db/v1/queries/metadata.rs`

## Table of Contents

* [async fn create_meta_table](#async-fn-create_meta_table)
* [async fn get_meta_value](#async-fn-get_meta_value)
* [async fn set_meta_value](#async-fn-set_meta_value)
* [async fn meta_table_exists](#async-fn-meta_table_exists)
* [async fn cleanup_duplicate_keys](#async-fn-cleanup_duplicate_keys)
* [async fn initialize_metadata_system](#async-fn-initialize_metadata_system)
* [struct MetadataCache ](#struct-MetadataCache-)

# Public Items

## async fn create_meta_table

```rust
pub async fn create_meta_table(pool: &Pool<MySql>) -> Result<()> {
```

Global mutex for synchronizing metadata operations.

This mutex prevents race conditions when multiple threads attempt to modify
the metadata table simultaneously. It's particularly important for operations
like table creation and key deduplication which require exclusive access.
Creates the metadata table in the database if it doesn't already exist.

This function ensures that the system has a place to store key-value metadata.
It uses a mutex to prevent multiple threads from attempting to create the table
simultaneously, and includes schema optimizations like indices and uniqueness constraints.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Table was successfully created or already existed
* `Err(anyhow::Error)` - Failed to create the table

# Concurrency

This function acquires the global metadata mutex to ensure thread safety.
If the table already exists, it returns immediately without performing any changes.

# Schema

The metadata table is created with the following schema:
- `id`: Auto-incrementing primary key
- `key`: Unique string identifier (indexed for fast lookups)
- `value`: Text field storing the metadata value
- `created_at`: Timestamp of when the record was created
- `updated_at`: Timestamp of the last update to the record

Global mutex for synchronizing metadata operations.

This mutex prevents race conditions when multiple threads attempt to modify
the metadata table simultaneously. It's particularly important for operations
like table creation and key deduplication which require exclusive access.
Creates the metadata table in the database if it doesn't already exist.

This function ensures that the system has a place to store key-value metadata.
It uses a mutex to prevent multiple threads from attempting to create the table
simultaneously, and includes schema optimizations like indices and uniqueness constraints.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Table was successfully created or already existed
* `Err(anyhow::Error)` - Failed to create the table

# Concurrency

This function acquires the global metadata mutex to ensure thread safety.
If the table already exists, it returns immediately without performing any changes.

# Schema

The metadata table is created with the following schema:
- `id`: Auto-incrementing primary key
- `key`: Unique string identifier (indexed for fast lookups)
- `value`: Text field storing the metadata value
- `created_at`: Timestamp of when the record was created
- `updated_at`: Timestamp of the last update to the record

## async fn get_meta_value

```rust
pub async fn get_meta_value(pool: &Pool<MySql>, key: &str) -> Result<String> {
```

Global mutex for synchronizing metadata operations.

This mutex prevents race conditions when multiple threads attempt to modify
the metadata table simultaneously. It's particularly important for operations
like table creation and key deduplication which require exclusive access.
Creates the metadata table in the database if it doesn't already exist.

This function ensures that the system has a place to store key-value metadata.
It uses a mutex to prevent multiple threads from attempting to create the table
simultaneously, and includes schema optimizations like indices and uniqueness constraints.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Table was successfully created or already existed
* `Err(anyhow::Error)` - Failed to create the table

# Concurrency

This function acquires the global metadata mutex to ensure thread safety.
If the table already exists, it returns immediately without performing any changes.

# Schema

The metadata table is created with the following schema:
- `id`: Auto-incrementing primary key
- `key`: Unique string identifier (indexed for fast lookups)
- `value`: Text field storing the metadata value
- `created_at`: Timestamp of when the record was created
- `updated_at`: Timestamp of the last update to the record
Retrieves a metadata value by its key.

This function performs a simple lookup in the metadata table to retrieve
the value associated with the provided key.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key whose value to retrieve

# Returns

* `Ok(String)` - Successfully retrieved the value for the key
* `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist

# Error Handling

Returns an error if the key doesn't exist in the metadata table or if a database
error occurs during the query execution.

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.

Global mutex for synchronizing metadata operations.

This mutex prevents race conditions when multiple threads attempt to modify
the metadata table simultaneously. It's particularly important for operations
like table creation and key deduplication which require exclusive access.
Creates the metadata table in the database if it doesn't already exist.

This function ensures that the system has a place to store key-value metadata.
It uses a mutex to prevent multiple threads from attempting to create the table
simultaneously, and includes schema optimizations like indices and uniqueness constraints.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Table was successfully created or already existed
* `Err(anyhow::Error)` - Failed to create the table

# Concurrency

This function acquires the global metadata mutex to ensure thread safety.
If the table already exists, it returns immediately without performing any changes.

# Schema

The metadata table is created with the following schema:
- `id`: Auto-incrementing primary key
- `key`: Unique string identifier (indexed for fast lookups)
- `value`: Text field storing the metadata value
- `created_at`: Timestamp of when the record was created
- `updated_at`: Timestamp of the last update to the record
Retrieves a metadata value by its key.

This function performs a simple lookup in the metadata table to retrieve
the value associated with the provided key.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key whose value to retrieve

# Returns

* `Ok(String)` - Successfully retrieved the value for the key
* `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist

# Error Handling

Returns an error if the key doesn't exist in the metadata table or if a database
error occurs during the query execution.

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.

## async fn set_meta_value

```rust
pub async fn set_meta_value(pool: &Pool<MySql>, key: &str, value: &str) -> Result<()> {
```

Global mutex for synchronizing metadata operations.

This mutex prevents race conditions when multiple threads attempt to modify
the metadata table simultaneously. It's particularly important for operations
like table creation and key deduplication which require exclusive access.
Creates the metadata table in the database if it doesn't already exist.

This function ensures that the system has a place to store key-value metadata.
It uses a mutex to prevent multiple threads from attempting to create the table
simultaneously, and includes schema optimizations like indices and uniqueness constraints.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Table was successfully created or already existed
* `Err(anyhow::Error)` - Failed to create the table

# Concurrency

This function acquires the global metadata mutex to ensure thread safety.
If the table already exists, it returns immediately without performing any changes.

# Schema

The metadata table is created with the following schema:
- `id`: Auto-incrementing primary key
- `key`: Unique string identifier (indexed for fast lookups)
- `value`: Text field storing the metadata value
- `created_at`: Timestamp of when the record was created
- `updated_at`: Timestamp of the last update to the record
Retrieves a metadata value by its key.

This function performs a simple lookup in the metadata table to retrieve
the value associated with the provided key.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key whose value to retrieve

# Returns

* `Ok(String)` - Successfully retrieved the value for the key
* `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist

# Error Handling

Returns an error if the key doesn't exist in the metadata table or if a database
error occurs during the query execution.

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.
Sets a metadata value for a specific key.

This function stores a key-value pair in the metadata table. If the key already
exists, its value is updated. The operation is performed atomically within a
transaction and is protected by a mutex to prevent concurrent modifications.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key to associate with the value
* `value` - The value to store

# Returns

* `Ok(())` - Successfully stored the key-value pair
* `Err(anyhow::Error)` - Failed to store the key-value pair

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
when multiple threads attempt to modify the same key.

# Transaction Handling

This function uses a database transaction that:
1. Deletes any existing entries with the same key
2. Inserts the new key-value pair

If any part of this operation fails, the entire transaction is rolled back,
preserving data consistency.

Global mutex for synchronizing metadata operations.

This mutex prevents race conditions when multiple threads attempt to modify
the metadata table simultaneously. It's particularly important for operations
like table creation and key deduplication which require exclusive access.
Creates the metadata table in the database if it doesn't already exist.

This function ensures that the system has a place to store key-value metadata.
It uses a mutex to prevent multiple threads from attempting to create the table
simultaneously, and includes schema optimizations like indices and uniqueness constraints.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Table was successfully created or already existed
* `Err(anyhow::Error)` - Failed to create the table

# Concurrency

This function acquires the global metadata mutex to ensure thread safety.
If the table already exists, it returns immediately without performing any changes.

# Schema

The metadata table is created with the following schema:
- `id`: Auto-incrementing primary key
- `key`: Unique string identifier (indexed for fast lookups)
- `value`: Text field storing the metadata value
- `created_at`: Timestamp of when the record was created
- `updated_at`: Timestamp of the last update to the record
Retrieves a metadata value by its key.

This function performs a simple lookup in the metadata table to retrieve
the value associated with the provided key.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key whose value to retrieve

# Returns

* `Ok(String)` - Successfully retrieved the value for the key
* `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist

# Error Handling

Returns an error if the key doesn't exist in the metadata table or if a database
error occurs during the query execution.

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.
Sets a metadata value for a specific key.

This function stores a key-value pair in the metadata table. If the key already
exists, its value is updated. The operation is performed atomically within a
transaction and is protected by a mutex to prevent concurrent modifications.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key to associate with the value
* `value` - The value to store

# Returns

* `Ok(())` - Successfully stored the key-value pair
* `Err(anyhow::Error)` - Failed to store the key-value pair

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
when multiple threads attempt to modify the same key.

# Transaction Handling

This function uses a database transaction that:
1. Deletes any existing entries with the same key
2. Inserts the new key-value pair

If any part of this operation fails, the entire transaction is rolled back,
preserving data consistency.

## async fn meta_table_exists

```rust
pub async fn meta_table_exists(pool: &Pool<MySql>) -> Result<bool> {
```

Global mutex for synchronizing metadata operations.

This mutex prevents race conditions when multiple threads attempt to modify
the metadata table simultaneously. It's particularly important for operations
like table creation and key deduplication which require exclusive access.
Creates the metadata table in the database if it doesn't already exist.

This function ensures that the system has a place to store key-value metadata.
It uses a mutex to prevent multiple threads from attempting to create the table
simultaneously, and includes schema optimizations like indices and uniqueness constraints.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Table was successfully created or already existed
* `Err(anyhow::Error)` - Failed to create the table

# Concurrency

This function acquires the global metadata mutex to ensure thread safety.
If the table already exists, it returns immediately without performing any changes.

# Schema

The metadata table is created with the following schema:
- `id`: Auto-incrementing primary key
- `key`: Unique string identifier (indexed for fast lookups)
- `value`: Text field storing the metadata value
- `created_at`: Timestamp of when the record was created
- `updated_at`: Timestamp of the last update to the record
Retrieves a metadata value by its key.

This function performs a simple lookup in the metadata table to retrieve
the value associated with the provided key.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key whose value to retrieve

# Returns

* `Ok(String)` - Successfully retrieved the value for the key
* `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist

# Error Handling

Returns an error if the key doesn't exist in the metadata table or if a database
error occurs during the query execution.

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.
Sets a metadata value for a specific key.

This function stores a key-value pair in the metadata table. If the key already
exists, its value is updated. The operation is performed atomically within a
transaction and is protected by a mutex to prevent concurrent modifications.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key to associate with the value
* `value` - The value to store

# Returns

* `Ok(())` - Successfully stored the key-value pair
* `Err(anyhow::Error)` - Failed to store the key-value pair

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
when multiple threads attempt to modify the same key.

# Transaction Handling

This function uses a database transaction that:
1. Deletes any existing entries with the same key
2. Inserts the new key-value pair

If any part of this operation fails, the entire transaction is rolled back,
preserving data consistency.
Internal function to check if the metadata table exists.

This function checks if the metadata table exists in the current database
without acquiring the metadata mutex. It's intended for internal use by
functions that already hold the mutex.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(bool)` - True if the table exists, false otherwise
* `Err(anyhow::Error)` - Failed to check if the table exists

# Note

This is an internal function not protected by the metadata mutex.
It should only be called from functions that already hold the mutex
or where concurrent access is not a concern.
Checks if the metadata table exists in the database.

This function provides a thread-safe way to check if the metadata table
has been created in the database.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(bool)` - True if the table exists, false otherwise
* `Err(anyhow::Error)` - Failed to check if the table exists

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.

Global mutex for synchronizing metadata operations.

This mutex prevents race conditions when multiple threads attempt to modify
the metadata table simultaneously. It's particularly important for operations
like table creation and key deduplication which require exclusive access.
Creates the metadata table in the database if it doesn't already exist.

This function ensures that the system has a place to store key-value metadata.
It uses a mutex to prevent multiple threads from attempting to create the table
simultaneously, and includes schema optimizations like indices and uniqueness constraints.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Table was successfully created or already existed
* `Err(anyhow::Error)` - Failed to create the table

# Concurrency

This function acquires the global metadata mutex to ensure thread safety.
If the table already exists, it returns immediately without performing any changes.

# Schema

The metadata table is created with the following schema:
- `id`: Auto-incrementing primary key
- `key`: Unique string identifier (indexed for fast lookups)
- `value`: Text field storing the metadata value
- `created_at`: Timestamp of when the record was created
- `updated_at`: Timestamp of the last update to the record
Retrieves a metadata value by its key.

This function performs a simple lookup in the metadata table to retrieve
the value associated with the provided key.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key whose value to retrieve

# Returns

* `Ok(String)` - Successfully retrieved the value for the key
* `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist

# Error Handling

Returns an error if the key doesn't exist in the metadata table or if a database
error occurs during the query execution.

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.
Sets a metadata value for a specific key.

This function stores a key-value pair in the metadata table. If the key already
exists, its value is updated. The operation is performed atomically within a
transaction and is protected by a mutex to prevent concurrent modifications.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key to associate with the value
* `value` - The value to store

# Returns

* `Ok(())` - Successfully stored the key-value pair
* `Err(anyhow::Error)` - Failed to store the key-value pair

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
when multiple threads attempt to modify the same key.

# Transaction Handling

This function uses a database transaction that:
1. Deletes any existing entries with the same key
2. Inserts the new key-value pair

If any part of this operation fails, the entire transaction is rolled back,
preserving data consistency.
Internal function to check if the metadata table exists.

This function checks if the metadata table exists in the current database
without acquiring the metadata mutex. It's intended for internal use by
functions that already hold the mutex.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(bool)` - True if the table exists, false otherwise
* `Err(anyhow::Error)` - Failed to check if the table exists

# Note

This is an internal function not protected by the metadata mutex.
It should only be called from functions that already hold the mutex
or where concurrent access is not a concern.
Checks if the metadata table exists in the database.

This function provides a thread-safe way to check if the metadata table
has been created in the database.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(bool)` - True if the table exists, false otherwise
* `Err(anyhow::Error)` - Failed to check if the table exists

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.

## async fn cleanup_duplicate_keys

```rust
pub async fn cleanup_duplicate_keys(pool: &Pool<MySql>) -> Result<usize> {
```

Global mutex for synchronizing metadata operations.

This mutex prevents race conditions when multiple threads attempt to modify
the metadata table simultaneously. It's particularly important for operations
like table creation and key deduplication which require exclusive access.
Creates the metadata table in the database if it doesn't already exist.

This function ensures that the system has a place to store key-value metadata.
It uses a mutex to prevent multiple threads from attempting to create the table
simultaneously, and includes schema optimizations like indices and uniqueness constraints.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Table was successfully created or already existed
* `Err(anyhow::Error)` - Failed to create the table

# Concurrency

This function acquires the global metadata mutex to ensure thread safety.
If the table already exists, it returns immediately without performing any changes.

# Schema

The metadata table is created with the following schema:
- `id`: Auto-incrementing primary key
- `key`: Unique string identifier (indexed for fast lookups)
- `value`: Text field storing the metadata value
- `created_at`: Timestamp of when the record was created
- `updated_at`: Timestamp of the last update to the record
Retrieves a metadata value by its key.

This function performs a simple lookup in the metadata table to retrieve
the value associated with the provided key.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key whose value to retrieve

# Returns

* `Ok(String)` - Successfully retrieved the value for the key
* `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist

# Error Handling

Returns an error if the key doesn't exist in the metadata table or if a database
error occurs during the query execution.

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.
Sets a metadata value for a specific key.

This function stores a key-value pair in the metadata table. If the key already
exists, its value is updated. The operation is performed atomically within a
transaction and is protected by a mutex to prevent concurrent modifications.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key to associate with the value
* `value` - The value to store

# Returns

* `Ok(())` - Successfully stored the key-value pair
* `Err(anyhow::Error)` - Failed to store the key-value pair

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
when multiple threads attempt to modify the same key.

# Transaction Handling

This function uses a database transaction that:
1. Deletes any existing entries with the same key
2. Inserts the new key-value pair

If any part of this operation fails, the entire transaction is rolled back,
preserving data consistency.
Internal function to check if the metadata table exists.

This function checks if the metadata table exists in the current database
without acquiring the metadata mutex. It's intended for internal use by
functions that already hold the mutex.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(bool)` - True if the table exists, false otherwise
* `Err(anyhow::Error)` - Failed to check if the table exists

# Note

This is an internal function not protected by the metadata mutex.
It should only be called from functions that already hold the mutex
or where concurrent access is not a concern.
Checks if the metadata table exists in the database.

This function provides a thread-safe way to check if the metadata table
has been created in the database.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(bool)` - True if the table exists, false otherwise
* `Err(anyhow::Error)` - Failed to check if the table exists

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.
Internal function to clean up duplicate metadata keys.

This function identifies and resolves duplicate keys in the metadata table
by keeping only the most recently updated entry for each key. It's intended
for internal use by functions that already hold the metadata mutex.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(usize)` - Number of duplicate entries that were removed
* `Err(anyhow::Error)` - Failed to clean up duplicate keys

# Process

For each key with multiple entries, this function:
1. Identifies the most recently updated entry by `updated_at` timestamp
2. Deletes all other entries with the same key
3. Logs a warning if duplicates were found

# Note

This is an internal function not protected by the metadata mutex.
It should only be called from functions that already hold the mutex.
Cleans up duplicate metadata keys in a thread-safe manner.

This function provides a public, mutex-protected interface to clean up
duplicate keys in the metadata table. It ensures that only one thread
can perform this operation at a time.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(usize)` - Number of duplicate entries that were removed
* `Err(anyhow::Error)` - Failed to clean up duplicate keys

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
when cleaning up duplicate keys.

# Use Cases

This function is useful for:
- Periodic maintenance of the metadata table
- Resolving inconsistencies that might have been introduced by bugs
- Cleaning up after schema migrations or application upgrades

Global mutex for synchronizing metadata operations.

This mutex prevents race conditions when multiple threads attempt to modify
the metadata table simultaneously. It's particularly important for operations
like table creation and key deduplication which require exclusive access.
Creates the metadata table in the database if it doesn't already exist.

This function ensures that the system has a place to store key-value metadata.
It uses a mutex to prevent multiple threads from attempting to create the table
simultaneously, and includes schema optimizations like indices and uniqueness constraints.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Table was successfully created or already existed
* `Err(anyhow::Error)` - Failed to create the table

# Concurrency

This function acquires the global metadata mutex to ensure thread safety.
If the table already exists, it returns immediately without performing any changes.

# Schema

The metadata table is created with the following schema:
- `id`: Auto-incrementing primary key
- `key`: Unique string identifier (indexed for fast lookups)
- `value`: Text field storing the metadata value
- `created_at`: Timestamp of when the record was created
- `updated_at`: Timestamp of the last update to the record
Retrieves a metadata value by its key.

This function performs a simple lookup in the metadata table to retrieve
the value associated with the provided key.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key whose value to retrieve

# Returns

* `Ok(String)` - Successfully retrieved the value for the key
* `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist

# Error Handling

Returns an error if the key doesn't exist in the metadata table or if a database
error occurs during the query execution.

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.
Sets a metadata value for a specific key.

This function stores a key-value pair in the metadata table. If the key already
exists, its value is updated. The operation is performed atomically within a
transaction and is protected by a mutex to prevent concurrent modifications.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key to associate with the value
* `value` - The value to store

# Returns

* `Ok(())` - Successfully stored the key-value pair
* `Err(anyhow::Error)` - Failed to store the key-value pair

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
when multiple threads attempt to modify the same key.

# Transaction Handling

This function uses a database transaction that:
1. Deletes any existing entries with the same key
2. Inserts the new key-value pair

If any part of this operation fails, the entire transaction is rolled back,
preserving data consistency.
Internal function to check if the metadata table exists.

This function checks if the metadata table exists in the current database
without acquiring the metadata mutex. It's intended for internal use by
functions that already hold the mutex.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(bool)` - True if the table exists, false otherwise
* `Err(anyhow::Error)` - Failed to check if the table exists

# Note

This is an internal function not protected by the metadata mutex.
It should only be called from functions that already hold the mutex
or where concurrent access is not a concern.
Checks if the metadata table exists in the database.

This function provides a thread-safe way to check if the metadata table
has been created in the database.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(bool)` - True if the table exists, false otherwise
* `Err(anyhow::Error)` - Failed to check if the table exists

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.
Internal function to clean up duplicate metadata keys.

This function identifies and resolves duplicate keys in the metadata table
by keeping only the most recently updated entry for each key. It's intended
for internal use by functions that already hold the metadata mutex.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(usize)` - Number of duplicate entries that were removed
* `Err(anyhow::Error)` - Failed to clean up duplicate keys

# Process

For each key with multiple entries, this function:
1. Identifies the most recently updated entry by `updated_at` timestamp
2. Deletes all other entries with the same key
3. Logs a warning if duplicates were found

# Note

This is an internal function not protected by the metadata mutex.
It should only be called from functions that already hold the mutex.
Cleans up duplicate metadata keys in a thread-safe manner.

This function provides a public, mutex-protected interface to clean up
duplicate keys in the metadata table. It ensures that only one thread
can perform this operation at a time.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(usize)` - Number of duplicate entries that were removed
* `Err(anyhow::Error)` - Failed to clean up duplicate keys

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
when cleaning up duplicate keys.

# Use Cases

This function is useful for:
- Periodic maintenance of the metadata table
- Resolving inconsistencies that might have been introduced by bugs
- Cleaning up after schema migrations or application upgrades

## async fn initialize_metadata_system

```rust
pub async fn initialize_metadata_system(pool: &Pool<MySql>) -> Result<()> {
```

Global mutex for synchronizing metadata operations.

This mutex prevents race conditions when multiple threads attempt to modify
the metadata table simultaneously. It's particularly important for operations
like table creation and key deduplication which require exclusive access.
Creates the metadata table in the database if it doesn't already exist.

This function ensures that the system has a place to store key-value metadata.
It uses a mutex to prevent multiple threads from attempting to create the table
simultaneously, and includes schema optimizations like indices and uniqueness constraints.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Table was successfully created or already existed
* `Err(anyhow::Error)` - Failed to create the table

# Concurrency

This function acquires the global metadata mutex to ensure thread safety.
If the table already exists, it returns immediately without performing any changes.

# Schema

The metadata table is created with the following schema:
- `id`: Auto-incrementing primary key
- `key`: Unique string identifier (indexed for fast lookups)
- `value`: Text field storing the metadata value
- `created_at`: Timestamp of when the record was created
- `updated_at`: Timestamp of the last update to the record
Retrieves a metadata value by its key.

This function performs a simple lookup in the metadata table to retrieve
the value associated with the provided key.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key whose value to retrieve

# Returns

* `Ok(String)` - Successfully retrieved the value for the key
* `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist

# Error Handling

Returns an error if the key doesn't exist in the metadata table or if a database
error occurs during the query execution.

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.
Sets a metadata value for a specific key.

This function stores a key-value pair in the metadata table. If the key already
exists, its value is updated. The operation is performed atomically within a
transaction and is protected by a mutex to prevent concurrent modifications.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key to associate with the value
* `value` - The value to store

# Returns

* `Ok(())` - Successfully stored the key-value pair
* `Err(anyhow::Error)` - Failed to store the key-value pair

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
when multiple threads attempt to modify the same key.

# Transaction Handling

This function uses a database transaction that:
1. Deletes any existing entries with the same key
2. Inserts the new key-value pair

If any part of this operation fails, the entire transaction is rolled back,
preserving data consistency.
Internal function to check if the metadata table exists.

This function checks if the metadata table exists in the current database
without acquiring the metadata mutex. It's intended for internal use by
functions that already hold the mutex.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(bool)` - True if the table exists, false otherwise
* `Err(anyhow::Error)` - Failed to check if the table exists

# Note

This is an internal function not protected by the metadata mutex.
It should only be called from functions that already hold the mutex
or where concurrent access is not a concern.
Checks if the metadata table exists in the database.

This function provides a thread-safe way to check if the metadata table
has been created in the database.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(bool)` - True if the table exists, false otherwise
* `Err(anyhow::Error)` - Failed to check if the table exists

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.
Internal function to clean up duplicate metadata keys.

This function identifies and resolves duplicate keys in the metadata table
by keeping only the most recently updated entry for each key. It's intended
for internal use by functions that already hold the metadata mutex.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(usize)` - Number of duplicate entries that were removed
* `Err(anyhow::Error)` - Failed to clean up duplicate keys

# Process

For each key with multiple entries, this function:
1. Identifies the most recently updated entry by `updated_at` timestamp
2. Deletes all other entries with the same key
3. Logs a warning if duplicates were found

# Note

This is an internal function not protected by the metadata mutex.
It should only be called from functions that already hold the mutex.
Cleans up duplicate metadata keys in a thread-safe manner.

This function provides a public, mutex-protected interface to clean up
duplicate keys in the metadata table. It ensures that only one thread
can perform this operation at a time.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(usize)` - Number of duplicate entries that were removed
* `Err(anyhow::Error)` - Failed to clean up duplicate keys

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
when cleaning up duplicate keys.

# Use Cases

This function is useful for:
- Periodic maintenance of the metadata table
- Resolving inconsistencies that might have been introduced by bugs
- Cleaning up after schema migrations or application upgrades
Initializes the metadata system, ensuring the table exists and is clean.

This function provides a safe way to initialize the metadata system by:
1. Creating the metadata table if it doesn't exist
2. Cleaning up any duplicate keys that might exist

It's designed to be called during application startup to ensure the metadata
system is in a consistent state before it's used.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Successfully initialized the metadata system
* `Err(anyhow::Error)` - Failed to initialize the metadata system

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
during initialization.

# Warning

If duplicate keys are found and cleaned up during initialization, an error
is logged as this could indicate issues with the application's use of the
metadata API.

Global mutex for synchronizing metadata operations.

This mutex prevents race conditions when multiple threads attempt to modify
the metadata table simultaneously. It's particularly important for operations
like table creation and key deduplication which require exclusive access.
Creates the metadata table in the database if it doesn't already exist.

This function ensures that the system has a place to store key-value metadata.
It uses a mutex to prevent multiple threads from attempting to create the table
simultaneously, and includes schema optimizations like indices and uniqueness constraints.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Table was successfully created or already existed
* `Err(anyhow::Error)` - Failed to create the table

# Concurrency

This function acquires the global metadata mutex to ensure thread safety.
If the table already exists, it returns immediately without performing any changes.

# Schema

The metadata table is created with the following schema:
- `id`: Auto-incrementing primary key
- `key`: Unique string identifier (indexed for fast lookups)
- `value`: Text field storing the metadata value
- `created_at`: Timestamp of when the record was created
- `updated_at`: Timestamp of the last update to the record
Retrieves a metadata value by its key.

This function performs a simple lookup in the metadata table to retrieve
the value associated with the provided key.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key whose value to retrieve

# Returns

* `Ok(String)` - Successfully retrieved the value for the key
* `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist

# Error Handling

Returns an error if the key doesn't exist in the metadata table or if a database
error occurs during the query execution.

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.
Sets a metadata value for a specific key.

This function stores a key-value pair in the metadata table. If the key already
exists, its value is updated. The operation is performed atomically within a
transaction and is protected by a mutex to prevent concurrent modifications.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key to associate with the value
* `value` - The value to store

# Returns

* `Ok(())` - Successfully stored the key-value pair
* `Err(anyhow::Error)` - Failed to store the key-value pair

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
when multiple threads attempt to modify the same key.

# Transaction Handling

This function uses a database transaction that:
1. Deletes any existing entries with the same key
2. Inserts the new key-value pair

If any part of this operation fails, the entire transaction is rolled back,
preserving data consistency.
Internal function to check if the metadata table exists.

This function checks if the metadata table exists in the current database
without acquiring the metadata mutex. It's intended for internal use by
functions that already hold the mutex.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(bool)` - True if the table exists, false otherwise
* `Err(anyhow::Error)` - Failed to check if the table exists

# Note

This is an internal function not protected by the metadata mutex.
It should only be called from functions that already hold the mutex
or where concurrent access is not a concern.
Checks if the metadata table exists in the database.

This function provides a thread-safe way to check if the metadata table
has been created in the database.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(bool)` - True if the table exists, false otherwise
* `Err(anyhow::Error)` - Failed to check if the table exists

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.
Internal function to clean up duplicate metadata keys.

This function identifies and resolves duplicate keys in the metadata table
by keeping only the most recently updated entry for each key. It's intended
for internal use by functions that already hold the metadata mutex.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(usize)` - Number of duplicate entries that were removed
* `Err(anyhow::Error)` - Failed to clean up duplicate keys

# Process

For each key with multiple entries, this function:
1. Identifies the most recently updated entry by `updated_at` timestamp
2. Deletes all other entries with the same key
3. Logs a warning if duplicates were found

# Note

This is an internal function not protected by the metadata mutex.
It should only be called from functions that already hold the mutex.
Cleans up duplicate metadata keys in a thread-safe manner.

This function provides a public, mutex-protected interface to clean up
duplicate keys in the metadata table. It ensures that only one thread
can perform this operation at a time.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(usize)` - Number of duplicate entries that were removed
* `Err(anyhow::Error)` - Failed to clean up duplicate keys

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
when cleaning up duplicate keys.

# Use Cases

This function is useful for:
- Periodic maintenance of the metadata table
- Resolving inconsistencies that might have been introduced by bugs
- Cleaning up after schema migrations or application upgrades
Initializes the metadata system, ensuring the table exists and is clean.

This function provides a safe way to initialize the metadata system by:
1. Creating the metadata table if it doesn't exist
2. Cleaning up any duplicate keys that might exist

It's designed to be called during application startup to ensure the metadata
system is in a consistent state before it's used.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Successfully initialized the metadata system
* `Err(anyhow::Error)` - Failed to initialize the metadata system

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
during initialization.

# Warning

If duplicate keys are found and cleaned up during initialization, an error
is logged as this could indicate issues with the application's use of the
metadata API.

## struct MetadataCache 

```rust
pub struct MetadataCache {
```

Global mutex for synchronizing metadata operations.

This mutex prevents race conditions when multiple threads attempt to modify
the metadata table simultaneously. It's particularly important for operations
like table creation and key deduplication which require exclusive access.
Creates the metadata table in the database if it doesn't already exist.

This function ensures that the system has a place to store key-value metadata.
It uses a mutex to prevent multiple threads from attempting to create the table
simultaneously, and includes schema optimizations like indices and uniqueness constraints.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Table was successfully created or already existed
* `Err(anyhow::Error)` - Failed to create the table

# Concurrency

This function acquires the global metadata mutex to ensure thread safety.
If the table already exists, it returns immediately without performing any changes.

# Schema

The metadata table is created with the following schema:
- `id`: Auto-incrementing primary key
- `key`: Unique string identifier (indexed for fast lookups)
- `value`: Text field storing the metadata value
- `created_at`: Timestamp of when the record was created
- `updated_at`: Timestamp of the last update to the record
Retrieves a metadata value by its key.

This function performs a simple lookup in the metadata table to retrieve
the value associated with the provided key.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key whose value to retrieve

# Returns

* `Ok(String)` - Successfully retrieved the value for the key
* `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist

# Error Handling

Returns an error if the key doesn't exist in the metadata table or if a database
error occurs during the query execution.

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.
Sets a metadata value for a specific key.

This function stores a key-value pair in the metadata table. If the key already
exists, its value is updated. The operation is performed atomically within a
transaction and is protected by a mutex to prevent concurrent modifications.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key to associate with the value
* `value` - The value to store

# Returns

* `Ok(())` - Successfully stored the key-value pair
* `Err(anyhow::Error)` - Failed to store the key-value pair

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
when multiple threads attempt to modify the same key.

# Transaction Handling

This function uses a database transaction that:
1. Deletes any existing entries with the same key
2. Inserts the new key-value pair

If any part of this operation fails, the entire transaction is rolled back,
preserving data consistency.
Internal function to check if the metadata table exists.

This function checks if the metadata table exists in the current database
without acquiring the metadata mutex. It's intended for internal use by
functions that already hold the mutex.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(bool)` - True if the table exists, false otherwise
* `Err(anyhow::Error)` - Failed to check if the table exists

# Note

This is an internal function not protected by the metadata mutex.
It should only be called from functions that already hold the mutex
or where concurrent access is not a concern.
Checks if the metadata table exists in the database.

This function provides a thread-safe way to check if the metadata table
has been created in the database.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(bool)` - True if the table exists, false otherwise
* `Err(anyhow::Error)` - Failed to check if the table exists

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.
Internal function to clean up duplicate metadata keys.

This function identifies and resolves duplicate keys in the metadata table
by keeping only the most recently updated entry for each key. It's intended
for internal use by functions that already hold the metadata mutex.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(usize)` - Number of duplicate entries that were removed
* `Err(anyhow::Error)` - Failed to clean up duplicate keys

# Process

For each key with multiple entries, this function:
1. Identifies the most recently updated entry by `updated_at` timestamp
2. Deletes all other entries with the same key
3. Logs a warning if duplicates were found

# Note

This is an internal function not protected by the metadata mutex.
It should only be called from functions that already hold the mutex.
Cleans up duplicate metadata keys in a thread-safe manner.

This function provides a public, mutex-protected interface to clean up
duplicate keys in the metadata table. It ensures that only one thread
can perform this operation at a time.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(usize)` - Number of duplicate entries that were removed
* `Err(anyhow::Error)` - Failed to clean up duplicate keys

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
when cleaning up duplicate keys.

# Use Cases

This function is useful for:
- Periodic maintenance of the metadata table
- Resolving inconsistencies that might have been introduced by bugs
- Cleaning up after schema migrations or application upgrades
Initializes the metadata system, ensuring the table exists and is clean.

This function provides a safe way to initialize the metadata system by:
1. Creating the metadata table if it doesn't exist
2. Cleaning up any duplicate keys that might exist

It's designed to be called during application startup to ensure the metadata
system is in a consistent state before it's used.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Successfully initialized the metadata system
* `Err(anyhow::Error)` - Failed to initialize the metadata system

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
during initialization.

# Warning

If duplicate keys are found and cleaned up during initialization, an error
is logged as this could indicate issues with the application's use of the
metadata API.
Cache implementation for metadata to reduce database access.

This cache maintains an in-memory copy of metadata values to minimize
database queries. It provides methods to get and set values, as well as
to refresh the entire cache from the database.

# Fields

* `pool` - Database connection pool for executing queries
* `cache` - In-memory hash map storing key-value pairs

# Thread Safety

This struct is not thread-safe on its own and should either be used from a
single thread or wrapped in a synchronization primitive like `Arc<Mutex<MetadataCache>>`.

# Performance Considerations

The cache can significantly reduce database load for frequently accessed
metadata values, but it can become stale if other processes modify the
metadata table directly. Use `refresh_cache` periodically or after expected
external changes.

Global mutex for synchronizing metadata operations.

This mutex prevents race conditions when multiple threads attempt to modify
the metadata table simultaneously. It's particularly important for operations
like table creation and key deduplication which require exclusive access.
Creates the metadata table in the database if it doesn't already exist.

This function ensures that the system has a place to store key-value metadata.
It uses a mutex to prevent multiple threads from attempting to create the table
simultaneously, and includes schema optimizations like indices and uniqueness constraints.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Table was successfully created or already existed
* `Err(anyhow::Error)` - Failed to create the table

# Concurrency

This function acquires the global metadata mutex to ensure thread safety.
If the table already exists, it returns immediately without performing any changes.

# Schema

The metadata table is created with the following schema:
- `id`: Auto-incrementing primary key
- `key`: Unique string identifier (indexed for fast lookups)
- `value`: Text field storing the metadata value
- `created_at`: Timestamp of when the record was created
- `updated_at`: Timestamp of the last update to the record
Retrieves a metadata value by its key.

This function performs a simple lookup in the metadata table to retrieve
the value associated with the provided key.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key whose value to retrieve

# Returns

* `Ok(String)` - Successfully retrieved the value for the key
* `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist

# Error Handling

Returns an error if the key doesn't exist in the metadata table or if a database
error occurs during the query execution.

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.
Sets a metadata value for a specific key.

This function stores a key-value pair in the metadata table. If the key already
exists, its value is updated. The operation is performed atomically within a
transaction and is protected by a mutex to prevent concurrent modifications.

# Arguments

* `pool` - Database connection pool for executing the query
* `key` - The unique key to associate with the value
* `value` - The value to store

# Returns

* `Ok(())` - Successfully stored the key-value pair
* `Err(anyhow::Error)` - Failed to store the key-value pair

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
when multiple threads attempt to modify the same key.

# Transaction Handling

This function uses a database transaction that:
1. Deletes any existing entries with the same key
2. Inserts the new key-value pair

If any part of this operation fails, the entire transaction is rolled back,
preserving data consistency.
Internal function to check if the metadata table exists.

This function checks if the metadata table exists in the current database
without acquiring the metadata mutex. It's intended for internal use by
functions that already hold the mutex.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(bool)` - True if the table exists, false otherwise
* `Err(anyhow::Error)` - Failed to check if the table exists

# Note

This is an internal function not protected by the metadata mutex.
It should only be called from functions that already hold the mutex
or where concurrent access is not a concern.
Checks if the metadata table exists in the database.

This function provides a thread-safe way to check if the metadata table
has been created in the database.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(bool)` - True if the table exists, false otherwise
* `Err(anyhow::Error)` - Failed to check if the table exists

# Concurrency

This function doesn't acquire the metadata mutex since it only performs a read
operation, which doesn't risk data corruption.
Internal function to clean up duplicate metadata keys.

This function identifies and resolves duplicate keys in the metadata table
by keeping only the most recently updated entry for each key. It's intended
for internal use by functions that already hold the metadata mutex.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(usize)` - Number of duplicate entries that were removed
* `Err(anyhow::Error)` - Failed to clean up duplicate keys

# Process

For each key with multiple entries, this function:
1. Identifies the most recently updated entry by `updated_at` timestamp
2. Deletes all other entries with the same key
3. Logs a warning if duplicates were found

# Note

This is an internal function not protected by the metadata mutex.
It should only be called from functions that already hold the mutex.
Cleans up duplicate metadata keys in a thread-safe manner.

This function provides a public, mutex-protected interface to clean up
duplicate keys in the metadata table. It ensures that only one thread
can perform this operation at a time.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(usize)` - Number of duplicate entries that were removed
* `Err(anyhow::Error)` - Failed to clean up duplicate keys

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
when cleaning up duplicate keys.

# Use Cases

This function is useful for:
- Periodic maintenance of the metadata table
- Resolving inconsistencies that might have been introduced by bugs
- Cleaning up after schema migrations or application upgrades
Initializes the metadata system, ensuring the table exists and is clean.

This function provides a safe way to initialize the metadata system by:
1. Creating the metadata table if it doesn't exist
2. Cleaning up any duplicate keys that might exist

It's designed to be called during application startup to ensure the metadata
system is in a consistent state before it's used.

# Arguments

* `pool` - Database connection pool for executing the query

# Returns

* `Ok(())` - Successfully initialized the metadata system
* `Err(anyhow::Error)` - Failed to initialize the metadata system

# Concurrency

This function acquires the global metadata mutex to ensure thread safety
during initialization.

# Warning

If duplicate keys are found and cleaned up during initialization, an error
is logged as this could indicate issues with the application's use of the
metadata API.
Cache implementation for metadata to reduce database access.

This cache maintains an in-memory copy of metadata values to minimize
database queries. It provides methods to get and set values, as well as
to refresh the entire cache from the database.

# Fields

* `pool` - Database connection pool for executing queries
* `cache` - In-memory hash map storing key-value pairs

# Thread Safety

This struct is not thread-safe on its own and should either be used from a
single thread or wrapped in a synchronization primitive like `Arc<Mutex<MetadataCache>>`.

# Performance Considerations

The cache can significantly reduce database load for frequently accessed
metadata values, but it can become stale if other processes modify the
metadata table directly. Use `refresh_cache` periodically or after expected
external changes.

