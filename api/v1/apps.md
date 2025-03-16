# apps

Path: `src/api/v1/apps.rs`

## Table of Contents

* [async fn release](#async-fn-release)

# Public Items

## async fn release

```rust
pub async fn release(
    app_id: String,
    release_version: String,
    content_type: &ContentType,
    data: Data<'_>,
) -> Result<Status, Status> {
```

Releases a new version of the target application by uploading an artifact.

# Arguments

* `content_type` - The content type of the data being uploaded.
* `data` - The data stream of the artifact being uploaded.

# Returns

* `Status::Ok` - If the artifact is successfully uploaded and added to the build jobs list.
* `Status::BadRequest` - If there is an error in the upload process.

# Details

This route handles the release of a new version of an application by:
1. Uploading the provided artifact to the build artifacts list.
2. Adding the artifact to the list of build jobs for the Forge instances to pick up and process.

The actual implementation of the release process is delegated to the `helpers::release::release`
function, as it is quite extensive.

Releases a new version of the target application by uploading an artifact.

# Arguments

* `content_type` - The content type of the data being uploaded.
* `data` - The data stream of the artifact being uploaded.

# Returns

* `Status::Ok` - If the artifact is successfully uploaded and added to the build jobs list.
* `Status::BadRequest` - If there is an error in the upload process.

# Details

This route handles the release of a new version of an application by:
1. Uploading the provided artifact to the build artifacts list.
2. Adding the artifact to the list of build jobs for the Forge instances to pick up and process.

The actual implementation of the release process is delegated to the `helpers::release::release`
function, as it is quite extensive.

