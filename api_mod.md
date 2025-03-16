# mod (src/api)

Path: `src/api/mod.rs`

## Table of Contents

/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/mod.rs:

pub mod v1;
pub mod v2;
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/apps.rs:

use crate::db::tables::App;
use crate::db::v1::queries as db;
use rocket::http::Status;
use rocket::serde::json::{json, Json, Value};
use rocket::{delete, get, http::ContentType, post, put, Data, State};
use serde::{Deserialize, Serialize};
use sqlx::MySql;
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::RwLock;

// Types
#[derive(Debug, Serialize, Deserialize, Clone)]
pub struct Application {
    id: String,
    name: String,
    owner: String,
    instances: i64,
    memory: i64, // in MB
    status: String,
    created_at: chrono::DateTime<chrono::Utc>,
    updated_at: chrono::DateTime<chrono::Utc>,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct ScaleRequest {
    instances: i32,
    memory: i32,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct AppStats {
    cpu_usage: f64,
    memory_usage: i64,
    disk_usage: i64,
    requests_per_second: f64,
    response_time_ms: i64,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct CreateAppRequest {
    name: String,
    memory: i64,
    instances: i64,
    org_id: i64,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct UpdateAppRequest {
    name: String,
    memory: i64,
    instances: i64,
    org_id: i64,
}

// State management
type AppStore = Arc<RwLock<HashMap<String, Application>>>;

// List all applications
#[get("/apps?<page>&<per_page>")]
pub async fn list_apps(
    page: i64,
    per_page: i64,
    pool: &State<sqlx::Pool<MySql>>,
) -> Json<Vec<App>> {
    let apps = db::app::list_apps(pool, page, per_page).await.unwrap();
    println!("Found {} apps", apps.len());
    let apps_vec: Vec<App> = apps.into_iter().collect();
    println!("Returning {} apps", apps_vec.len());
    Json(apps_vec)
}

// Get specific application
#[get("/apps/<app_id>")]
pub async fn get_app(app_id: i64, pool: &State<sqlx::Pool<MySql>>) -> Option<Json<App>> {
    let app_result = db::app::get_app_by_id(pool, app_id).await;
    let app: Option<App> = match app_result {
        Ok(app) => Some(app),
        Err(_) => {
            println!(
                "Client requested app: {} but the app could not be found by the DB query",
                app_id
            );
            None
        }
    };
    app.map(Json)
}

// Create new application
#[post("/apps", format = "json", data = "<app_request>")]
pub async fn create_app(
    app_request: Json<CreateAppRequest>,
    pool: &State<sqlx::Pool<MySql>>,
) -> Json<App> {
    // let mut apps = store.write().await;

    let app = db::app::create_app(
        pool,
        &app_request.name,
        app_request.org_id,
        None,
        None,
        None,
        None,
    )
    .await
    .unwrap();
    Json(app)
}

#[post("/apps/<app_id>", format = "json", data = "<app_request>")]
pub async fn update_app(
    app_request: Json<UpdateAppRequest>,
    pool: &State<sqlx::Pool<MySql>>,
    app_id: i64,
) -> Json<App> {
    let app = db::app::update_app(
        pool,
        app_id,
        Some(&app_request.name),
        None,
        None,
        None,
        None,
        None,
    )
    .await
    .unwrap();

    Json(app)
}

// Get application statistics
#[get("/apps/<app_id>/stats")]
pub async fn get_app_stats(app_id: String, pool: &State<sqlx::Pool<MySql>>) -> Json<AppStats> {
    let app_stats = AppStats {
        cpu_usage: 0.0,
        memory_usage: 0,
        disk_usage: 0,
        requests_per_second: 0.0,
        response_time_ms: 0,
    };
    Json(app_stats)
}

// Start application
#[put("/apps/<app_id>/start")]
pub async fn start_app(app_id: String) -> Option<Json<Application>> {
    todo!()
}

// Stop application
#[put("/apps/<app_id>/stop")]
pub async fn stop_app(app_id: String) -> Option<Json<Application>> {
    todo!()
}

// Scale application
#[put("/apps/<app_id>/scale", format = "json", data = "<scale>")]
pub async fn scale_app(app_id: String, scale: Json<ScaleRequest>) -> Option<Json<Application>> {
    todo!()
}

// Delete application
#[delete("/apps/<app_id>")]
pub async fn delete_app(
    app_id: String,
    pool: &State<sqlx::Pool<MySql>>,
) -> Result<Json<Value>, (rocket::http::Status, String)> {
    match app_id.parse::<i64>() {
        Ok(id) => {
            db::app::delete_app(pool, id).await.unwrap();
            Ok(Json(json!({ "status": "deleted" })))
        }
        Err(e) => {
            let code = rocket::http::Status::Ok;
            Err((code, format!("{e}")))
        }
    }
}

/// Releases a new version of the target application by uploading an artifact.
///
/// # Arguments
///
/// * `content_type` - The content type of the data being uploaded.
/// * `data` - The data stream of the artifact being uploaded.
///
/// # Returns
///
/// * `Status::Ok` - If the artifact is successfully uploaded and added to the build jobs list.
/// * `Status::BadRequest` - If there is an error in the upload process.
///
/// # Details
///
/// This route handles the release of a new version of an application by:
/// 1. Uploading the provided artifact to the build artifacts list.
/// 2. Adding the artifact to the list of build jobs for the Forge instances to pick up and process.
///
/// The actual implementation of the release process is delegated to the `helpers::release::release`
/// function, as it is quite extensive.
#[post(
    "/apps/<app_id>/releases/<release_version>/upload",
    format = "multipart/form-data",
    data = "<data>"
)]
pub async fn release(
    app_id: String,
    release_version: String,
    content_type: &ContentType,
    data: Data<'_>,
) -> Result<Status, Status> {
    // See if the app exists in DB
    // If not create new app and return app ID
    // If so we need to fetch the existing app ID
    //Create the build recrd in builds table using the app ID

    // Accept the release tarball and save it to the filesystem

    super::helpers::release::release(app_id, release_version, content_type, data).await
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/audit_log.rs:

use crate::db::v1::queries as db;
use rocket::get;
use rocket::post;
use rocket::serde::json::Json;
use rocket::State;
use sqlx::MySql;

#[post("/audit_log", format = "json", data = "<audit_log>")]
pub async fn create_audit_log(
    pool: &State<sqlx::Pool<MySql>>,
    audit_log: Json<crate::db::v1::tables::AuditLog>,
) -> Json<crate::db::v1::tables::AuditLog> {
    let audit_log_result = db::audit_log::create_audit_log(
        pool,
        audit_log.user_id,
        audit_log.org_id,
        &audit_log.action,
        &audit_log.resource_type,
        //TODO: We should look into not cloning this in the future if possible
        audit_log.resource_id.clone(),
    )
    .await
    .unwrap();

    Json(audit_log_result)
}

#[get("/audit_logs?<page>&<per_page>")]
pub async fn list_audit_logs(
    pool: &State<sqlx::Pool<MySql>>,
    page: Option<u32>,
    per_page: Option<u32>,
) -> Json<Vec<crate::db::v1::tables::AuditLog>> {
    let page: i64 = page.unwrap_or(1).into();
    let per_page: i64 = per_page.unwrap_or(10).into();

    let audit_logs = db::audit_log::list_audit_logs_paginated(pool, per_page, page)
        .await
        .unwrap();

    Json(audit_logs)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/builds.rs:

use crate::db::tables::Build;
use crate::db::v1::queries as db;
use rocket::http::Status;
use rocket::serde::json::Json;
use rocket::{delete, get, http::ContentType, post, put, Data, State};
use sqlx::MySql;

// List all builds (Paginated)
#[get("/builds?<page>&<per_page>")]
pub async fn list_builds(
    pool: &State<sqlx::Pool<MySql>>,
    page: Option<u32>,
    per_page: Option<u32>,
) -> Json<Vec<Build>> {
    let page: i64 = page.unwrap_or(1).into();
    let per_page: i64 = per_page.unwrap_or(10).into();

    let builds = db::build::list_builds_paginated(pool, per_page, page)
        .await
        .unwrap();

    Json(builds)
}

// List builds for a specific app (paginated)
#[get("/apps/<app_id>/builds?<page>&<per_page>")]
pub async fn list_builds_for_app(
    pool: &State<sqlx::Pool<MySql>>,
    app_id: i64,
    page: Option<u32>,
    per_page: Option<u32>,
) -> Json<Vec<Build>> {
    let page: i64 = page.unwrap_or(1).into();
    let per_page: i64 = per_page.unwrap_or(10).into();
    let offset = (page - 1) * per_page;

    let builds = db::build::list_builds_for_app_paginated(pool, app_id, per_page, offset)
        .await
        .unwrap();

    Json(builds)
}

// Get a build by ID
#[get("/builds/<build_id>")]
pub async fn get_build(pool: &State<sqlx::Pool<MySql>>, build_id: i64) -> Json<Build> {
    let build = db::build::get_build_by_id(pool, build_id).await.unwrap();

    Json(build)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/deploy.rs:

use rocket::get;
use rocket::http::Status;
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
pub struct DeployPermissions {
    max_file_count: u64,
}
impl Default for DeployPermissions {
    fn default() -> Self {
        Self {
            max_file_count: 45000000,
        }
    }
}
//TODO: replace with proxy
#[get("/deploy/permissions")]
pub fn deploy_permissions() -> Result<rocket::serde::json::Json<DeployPermissions>, Status> {
    Ok(rocket::serde::json::Json(DeployPermissions::default()))
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/helpers/mod.rs:

pub mod release;
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/helpers/release.rs:

use rocket::data::Data;
use rocket::http::ContentType;
use rocket::http::Status;
use rocket_multipart_form_data::{
    MultipartFormData, MultipartFormDataField, MultipartFormDataOptions,
};
use std::fs;

pub async fn release<'a>(
    app_id: String,
    release_version: String,
    content_type: &ContentType,
    data: Data<'a>,
) -> Result<Status, Status> {
    println!("Starting deploy handler");
    println!("Content-Type: {:?}", content_type);

    println!("Build started for app: {:#?}", app_id);

    let mut options = MultipartFormDataOptions::new();

    // Add multiple possible field names to help debug
    options
        .allowed_fields
        .push(MultipartFormDataField::file("media").size_limit(5 * 1024 * 1024 * 1024));
    options
        .allowed_fields
        .push(MultipartFormDataField::file("file").size_limit(5 * 1024 * 1024 * 1024));
    options
        .allowed_fields
        .push(MultipartFormDataField::file("upload").size_limit(5 * 1024 * 1024 * 1024));

    // Parse form data with detailed error handling
    let form_data = match MultipartFormData::parse(content_type, data, options).await {
        Ok(form) => {
            println!("Successfully parsed form data");
            form
        }
        Err(e) => {
            println!("Error parsing form data: {:?}", e);
            return Err(Status::new(400));
        }
    };

    // Print ALL available fields for debugging
    println!("Available fields in form_data:");
    println!("Raw fields: {:#?}", form_data.raw);
    println!("Text fields: {:#?}", form_data.texts);
    println!("Files: {:#?}", form_data.files);

    // Check each possible file field for compatibility with CLI and third-party tools
    for field_name in ["media", "file", "upload"] {
        // if the field is found to have data accept the file and save it
        if let Some(files) = form_data.files.get(field_name) {
            println!("Found files in field '{}': {:?}", field_name, files);

            // Check if the file is valid, if so, process it
            if let Some(file) = files.first() {
                println!("Processing file:");
                println!("  Path: {:?}", file.path);
                println!("  Filename: {:?}", file.file_name);
                println!("  Content-Type: {:?}", file.content_type);

                let mut release_version = release_version.clone();

                // Create App directory
                if release_version.is_empty() {
                    release_version = uuid::Uuid::new_v4().to_string();
                }

                // Handle the case where the directory does not exist
                match fs::create_dir_all(format!("./Apps/{}/{}", app_id, release_version)) {
                    Ok(_) => {
                        let dir = std::path::PathBuf::from(format!(
                            "./Apps/{}/{}",
                            app_id, release_version
                        ));
                        let canon_dir = dir.canonicalize().unwrap();
                        log::info!("Created Directory at {}", canon_dir.display())
                    }
                    Err(_) => {
                        return Err::<Status, Status>(Status::new(500));
                    }
                }

                // Copy file with size verification
                let source_size = fs::metadata(&file.path)
                    .map_err(|_| Err::<Status, Status>(Status::new(500)))
                    .unwrap()
                    .len();

                println!("Source file size: {} bytes", source_size);

                match fs::copy(
                    &file.path,
                    format!("./Apps/{}/{}/release.tar.gz", app_id, release_version),
                ) {
                    Ok(bytes_written) => {
                        println!("Successfully wrote {} bytes", bytes_written);
                        if bytes_written == source_size {
                            return Ok(Status::new(200));
                        } else {
                            return Err(Status::new(500));
                        }
                    }
                    Err(e) => {
                        println!("Error copying file: {:?}", e);
                        return Err(Status::new(500));
                    }
                }
            } else {
                println!("No valid file found in request");
                return Err(Status::new(500));
            }
        }
    }
    Ok::<Status, Status>(Status::new(200))
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/instances.rs:

use crate::db::v1::tables::Instance;
use rocket::get;
use rocket::serde::json::Json;
use rocket::State;
use sqlx::MySql;

use crate::db::v1::queries::{self as db};

// List all applications
#[get("/apps/<app_id>/instances")]
pub async fn list_instances(pool: &State<sqlx::Pool<MySql>>, app_id: i64) -> Json<Vec<Instance>> {
    let instances = db::instance::list_instances(pool, app_id).await.unwrap();
    println!("Found {} instances", instances.len());
    let instances_vec: Vec<Instance> = instances.into_iter().collect();
    println!("Returning {} apps", instances_vec.len());
    Json(instances_vec)
}

// Get an instance by ID
#[get("/instances/<instance_id>")]
pub async fn get_instance(pool: &State<sqlx::Pool<MySql>>, instance_id: i64) -> Json<Instance> {
    let instance = db::instance::get_instance_by_id(pool, instance_id)
        .await
        .unwrap();
    println!("Found instance: {:?}", instance);
    Json(instance)
}

// Create a new instance
// NOTE: While this technically works we do not enable the endpoint in the API bacause you are meant to use the scaling tools to create instances

//   #[post("/app/<app_id>/instances")]
//   pub async fn create_instance(pool: &State<sqlx::Pool<MySql>>, app_id: i64, data: Json<CreateInstanceRequest>) -> Status {
//       let instance = db::instance::create_instance(pool, app_id, data.name.clone(), data.memory, data.cpu).await.unwrap();
//       println!("Created instance: {:?}", instance);
//       Status::Created
//   }

// Delete an instance
// NOTE: While this technically works we do not enable the endpoint in the API bacause you are meant to use the scaling tools to delete instances

//   #[delete("/instances/<instance_id>")]
//   pub async fn delete_instance(pool: &State<sqlx::Pool<MySql>>, instance_id: i64) -> Status {
//       let instance = db::instance::delete_instance(pool, instance_id).await.unwrap();
//       println!("Deleted instance: {:?}", instance);
//       Status::Ok
//   }
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/metadata.rs:

use crate::db::v1::queries as db;
use rocket::{get, post, State};
use sqlx::MySql;

#[get("/meta/<key>")]
pub async fn get_meta_value(
    pool: &State<sqlx::Pool<MySql>>,
    key: String,
) -> (rocket::http::Status, String) {
    let result = db::metadata::get_meta_value(pool, &key).await;
    match result {
        Ok(value) => (rocket::http::Status::Ok, value),
        Err(e) => (rocket::http::Status::NotFound, format!("{e:#}")),
    }
}

#[post("/meta/<key>", format = "json", data = "<value>")]
pub async fn set_meta_value(
    pool: &State<sqlx::Pool<MySql>>,
    key: String,
    value: String,
) -> (rocket::http::Status, String) {
    let result = db::metadata::set_meta_value(&**pool, &key, &value).await;
    match result {
        Ok(_) => (
            rocket::http::Status::Ok,
            "Meta value has been successfully set".to_string(),
        ),
        Err(e) => (rocket::http::Status::InternalServerError, format!("{e:#}")),
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/mod.rs:

use rocket::routes;

pub mod apps;
pub mod audit_log;
pub mod builds;
pub mod deploy;
pub mod helpers;
pub mod instances;
pub mod metadata;
pub mod permissions;
pub mod regions;
pub mod users;
//pub mod deployments;

use apps::*;
use audit_log::*;
use builds::*;
use deploy::*;
//use deployments::*;
use instances::*;
use metadata::*;
use permissions::*;
use regions::*;
use users::*;

pub fn routes() -> Vec<rocket::Route> {
    routes![
        // apps
        get_app,
        list_apps,
        create_app,
        release,
        delete_app,
        scale_app,
        start_app,
        stop_app,
        get_app_stats,
        update_app,
        // instances
        list_instances,
        get_instance,
        // deploy
        deploy_permissions,
        // users
        handle_create_user,
        handle_login,
        // permissions
        list_permission,
        get_permission_by_id,
        create_permission,
        delete_permission,
        // update_permission,

        // metadata
        get_meta_value,
        set_meta_value,
        // audit log
        create_audit_log,
        list_audit_logs,
        //Builds
        list_builds,
        list_builds_for_app,
        get_build,
        // regions
        list_regions, // get_region,
                      // delete_region,
                      // create_region,
                      // update_region

                      // deployments
                      //list_deployments
    ]
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/permissions.rs:

use crate::db::v1::queries as db;
use crate::db::v1::tables;
use rocket::{delete, get, post, serde::json::Json, State};
use sqlx::MySql;
// #[post("/app")]

// pub async fn update_permission() {

// }
#[get("/permissions/<id>")]
pub async fn get_permission_by_id(
    pool: &State<sqlx::Pool<MySql>>,
    id: i64,
) -> Json<tables::Permission> {
    let permission = db::permission::get_permission_by_id(pool, id)
        .await
        .unwrap();

    Json(permission)
}

#[get("/permissions")]
pub async fn list_permission(pool: &State<sqlx::Pool<MySql>>) -> Json<Vec<tables::Permission>> {
    let permissions = db::permission::list_permissions(pool).await.unwrap();

    Json(permissions)
}
#[post("/permissions", format = "json", data = "<permission>")]
pub async fn create_permission(
    pool: &State<sqlx::Pool<MySql>>,
    permission: Json<tables::Permission>,
) -> Json<tables::Permission> {
    let permission = db::permission::create_permission(
        pool,
        &permission.name,
        permission.description.clone(),
        permission.resource_type.clone().unwrap(),
    )
    .await
    .unwrap();
    Json(permission)
}

#[delete("/permissions/<id>")]
pub async fn delete_permission(
    pool: &State<sqlx::Pool<MySql>>,
    id: i64,
) -> (rocket::http::Status, String) {
    let result = db::permission::delete_permission(pool, id);
    match result.await {
        Ok(_) => (
            rocket::http::Status::Ok,
            "Permission has been successfully deleted".to_string(),
        ),
        Err(e) => (rocket::http::Status::InternalServerError, format!("{e:#}")),
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/regions.rs:

use crate::db::tables::Region;
use crate::db::v1::queries as db;
use rocket::http::Status;
use rocket::serde::json::{json, Json, Value};
use rocket::{delete, get, http::ContentType, post, put, Data, State};
use serde::{Deserialize, Serialize};
use sqlx::MySql;
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::RwLock;

#[derive(Debug, Serialize, Deserialize)]
pub struct CreateRegionRequest {
    /// The name of the region, e.g. 'us-east-1'
    name: String,
    /// A human-friendly name for the region, e.g. 'US East'
    display_name: String,
    /// What provider is responsible for this region? eg. 'kubernetes', 'docker', 'aws', 'gcp', 'azure', 'detee'
    provider: String,
    /// What does your cloud provicer call this region? e.g. 'us-east-1'
    provider_region: Option<String>,
    /// Country / State / province / City in which the data center is located
    location: Option<String>,
    /// Coordinates for the region, can be used for geolocation or mapping
    coordinates: Option<String>, // Will need conversion to POINT in DB layer
    /// The status of the region, can be used to indicate if the region is usable or not
    status: Option<String>, // ENUM('active', 'maintenance', 'offline', 'deprecated')
    /// Can be used to indicate if the region is visible and usable to all orgs
    is_public: Option<bool>,
    /// If you have multiple types of regions, for certain kinds of compute optimization
    class: Option<String>,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct UpdateRegionRequest {
    name: String,
    description: String,
    url: String,
    org_id: i64,
}

// List all regions paginated
#[get("/regions?<page>&<per_page>")]
pub async fn list_regions(
    pool: &State<sqlx::Pool<MySql>>,
    page: Option<i64>,
    per_page: Option<i64>,
) -> Json<Vec<Region>> {
    let regions = db::region::list_regions(pool, page, per_page)
        .await
        .unwrap();
    println!("Found {} regions", regions.len());
    let regions_vec: Vec<Region> = regions.into_iter().collect();
    println!("Returning {} regions", regions_vec.len());
    Json(regions_vec)
}

// TODO: (@tristanpoland) Fix these API endpoints to accept the correct data and pass it through to the query engine

// // Get a single region by ID
// #[get("/regions/<id>")]
// pub async fn get_region(id: String, pool: &State<sqlx::
// Pool<MySql>>) -> Result<Json<Region>, Status> {
//     let region = db::region::get_region_by_id(pool, &id).await.unwrap();
//     match region {
//         Some(region) => Ok(Json(region)),
//         None => Err(Status::NotFound),
//     }
// }
//
// // Create a new region
// #[post("/regions", format = "json", data = "<region_request>")]
// pub async fn create_region(
//     region_request: Json<CreateRegionRequest>,
//     pool: &State<sqlx::Pool<MySql>>
// ) -> Result<Json<Region>, Status> {
//     let region = db::region::create_region(
//         pool,
//         &region_request.name,
//         &region_request.description,
//         &region_request.url,
//         &region_request.org_id
//     ).await;
//     match region {
//         Ok(region) => Ok(Json(region)),
//         Err(_) => Err(Status::InternalServerError),
//     }
// }
//
// // Update an existing region
// #[put("/regions/<id>", format = "json", data = "<region_request>")]
// pub async fn update_region(
//     id: String,
//     region_request: Json<UpdateRegionRequest>,
//     pool: &State<sqlx::Pool<MySql>>
// )-> Result<Json<Region>, Status> {
//     let region = db::region::update_region(
//         pool,
//         &id,
//         &region_request.name,
//         &region_request.description,
//         &region_request.url,
//         &region_request.org_id
//     ).await;
//     match region {
//         Ok(region) => Ok(Json(region)),
//         Err(_) => Err(Status::InternalServerError),
//     }
// }
//
// // Delete a region
// #[delete("/regions/<id>")]
// pub async fn delete_region(id: String, pool: &State<sqlx::
// Pool<MySql>>) -> Result<Status, Status> {
//     let result = db::region::delete_region(pool, &id).await;
//     match result {
//         Ok(_) => Ok(Status::NoContent),
//         Err(_) => Err(Status::InternalServerError),
//     }
// }
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/users.rs:

use super::super::super::db::v1::queries::user::{create_user, login_user};
use log;
use rand::rngs::OsRng;
use rand::Rng;
use rocket::http::Status;
use rocket::post;
use rocket::response::status::Custom;
use rocket::State;
use sha2::{Digest, Sha256};
use sqlx::mysql::MySqlPool as Pool;

#[post("/users/create", data = "<data>")]
pub async fn handle_create_user(pool: &State<Pool>, data: String) -> Custom<String> {
    let data = match serde_json::from_str::<serde_json::Value>(&data) {
        Ok(d) => d,
        Err(_) => return Custom(Status::BadRequest, String::from("Not a valid JSON object")),
    };

    let username = match data.get("username").and_then(|u| u.as_str()) {
        Some(u) => u,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Username is required and must be a string"),
            )
        }
    };

    let password = match data.get("password").and_then(|p| p.as_str()) {
        Some(p) => p,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Password is required and must be a string"),
            )
        }
    };

    let email = match data.get("email").and_then(|e| e.as_str()) {
        Some(e) => e,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Email is required and must be a string"),
            )
        }
    };

    let active = match data.get("active").and_then(|a| a.as_u64()) {
        Some(a) => a as i32,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Active status is required and must be a number"),
            )
        }
    };

    let mut rng = OsRng;
    let salt: [u8; 16] = rng.gen();
    let salted = format!("{}{}", password, hex::encode(salt));
    let mut hasher = Sha256::new();
    hasher.update(salted.as_bytes());
    let password_hash = hex::encode(hasher.finalize());

    match create_user(pool, username, &password_hash, email, &active.to_string()).await {
        Ok(_) => Custom(Status::Ok, String::from("User created successfully")),
        Err(e) => {
            log::error!("Error creating user: {}", e);
            Custom(
                Status::InternalServerError,
                String::from("Error creating user"),
            )
        }
    }
}

#[post("/users/login", data = "<data>")]
pub async fn handle_login(pool: &State<Pool>, data: String) -> Custom<String> {
    let data = match serde_json::from_str::<serde_json::Value>(&data) {
        Ok(d) => d,
        Err(_) => return Custom(Status::BadRequest, String::from("Not a valid JSON object")),
    };

    let email = match data.get("email").and_then(|e| e.as_str()) {
        Some(e) => e,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Email is required and must be a string"),
            )
        }
    };

    let password = match data.get("password").and_then(|p| p.as_str()) {
        Some(p) => p,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Password is required and must be a string"),
            )
        }
    };

    // Note: You'll need to implement the actual login_user function in your queries module
    match login_user(pool, email, password).await {
        Ok(user) => Custom(Status::Ok, format!("Login successful: {:?}", user)),
        Err(e) => {
            log::error!("Error logging in user: {}", e);
            Custom(
                Status::InternalServerError,
                String::from("Error logging in user"),
            )
        }
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v2/mod.rs:

// To be designed

/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/mod.rs:

pub mod v1;
pub mod v2;
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/apps.rs:

use crate::db::tables::App;
use crate::db::v1::queries as db;
use rocket::http::Status;
use rocket::serde::json::{json, Json, Value};
use rocket::{delete, get, http::ContentType, post, put, Data, State};
use serde::{Deserialize, Serialize};
use sqlx::MySql;
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::RwLock;

// Types
#[derive(Debug, Serialize, Deserialize, Clone)]
pub struct Application {
    id: String,
    name: String,
    owner: String,
    instances: i64,
    memory: i64, // in MB
    status: String,
    created_at: chrono::DateTime<chrono::Utc>,
    updated_at: chrono::DateTime<chrono::Utc>,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct ScaleRequest {
    instances: i32,
    memory: i32,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct AppStats {
    cpu_usage: f64,
    memory_usage: i64,
    disk_usage: i64,
    requests_per_second: f64,
    response_time_ms: i64,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct CreateAppRequest {
    name: String,
    memory: i64,
    instances: i64,
    org_id: i64,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct UpdateAppRequest {
    name: String,
    memory: i64,
    instances: i64,
    org_id: i64,
}

// State management
type AppStore = Arc<RwLock<HashMap<String, Application>>>;

// List all applications
#[get("/apps?<page>&<per_page>")]
pub async fn list_apps(
    page: i64,
    per_page: i64,
    pool: &State<sqlx::Pool<MySql>>,
) -> Json<Vec<App>> {
    let apps = db::app::list_apps(pool, page, per_page).await.unwrap();
    println!("Found {} apps", apps.len());
    let apps_vec: Vec<App> = apps.into_iter().collect();
    println!("Returning {} apps", apps_vec.len());
    Json(apps_vec)
}

// Get specific application
#[get("/apps/<app_id>")]
pub async fn get_app(app_id: i64, pool: &State<sqlx::Pool<MySql>>) -> Option<Json<App>> {
    let app_result = db::app::get_app_by_id(pool, app_id).await;
    let app: Option<App> = match app_result {
        Ok(app) => Some(app),
        Err(_) => {
            println!(
                "Client requested app: {} but the app could not be found by the DB query",
                app_id
            );
            None
        }
    };
    app.map(Json)
}

// Create new application
#[post("/apps", format = "json", data = "<app_request>")]
pub async fn create_app(
    app_request: Json<CreateAppRequest>,
    pool: &State<sqlx::Pool<MySql>>,
) -> Json<App> {
    // let mut apps = store.write().await;

    let app = db::app::create_app(
        pool,
        &app_request.name,
        app_request.org_id,
        None,
        None,
        None,
        None,
    )
    .await
    .unwrap();
    Json(app)
}

#[post("/apps/<app_id>", format = "json", data = "<app_request>")]
pub async fn update_app(
    app_request: Json<UpdateAppRequest>,
    pool: &State<sqlx::Pool<MySql>>,
    app_id: i64,
) -> Json<App> {
    let app = db::app::update_app(
        pool,
        app_id,
        Some(&app_request.name),
        None,
        None,
        None,
        None,
        None,
    )
    .await
    .unwrap();

    Json(app)
}

// Get application statistics
#[get("/apps/<app_id>/stats")]
pub async fn get_app_stats(app_id: String, pool: &State<sqlx::Pool<MySql>>) -> Json<AppStats> {
    let app_stats = AppStats {
        cpu_usage: 0.0,
        memory_usage: 0,
        disk_usage: 0,
        requests_per_second: 0.0,
        response_time_ms: 0,
    };
    Json(app_stats)
}

// Start application
#[put("/apps/<app_id>/start")]
pub async fn start_app(app_id: String) -> Option<Json<Application>> {
    todo!()
}

// Stop application
#[put("/apps/<app_id>/stop")]
pub async fn stop_app(app_id: String) -> Option<Json<Application>> {
    todo!()
}

// Scale application
#[put("/apps/<app_id>/scale", format = "json", data = "<scale>")]
pub async fn scale_app(app_id: String, scale: Json<ScaleRequest>) -> Option<Json<Application>> {
    todo!()
}

// Delete application
#[delete("/apps/<app_id>")]
pub async fn delete_app(
    app_id: String,
    pool: &State<sqlx::Pool<MySql>>,
) -> Result<Json<Value>, (rocket::http::Status, String)> {
    match app_id.parse::<i64>() {
        Ok(id) => {
            db::app::delete_app(pool, id).await.unwrap();
            Ok(Json(json!({ "status": "deleted" })))
        }
        Err(e) => {
            let code = rocket::http::Status::Ok;
            Err((code, format!("{e}")))
        }
    }
}

/// Releases a new version of the target application by uploading an artifact.
///
/// # Arguments
///
/// * `content_type` - The content type of the data being uploaded.
/// * `data` - The data stream of the artifact being uploaded.
///
/// # Returns
///
/// * `Status::Ok` - If the artifact is successfully uploaded and added to the build jobs list.
/// * `Status::BadRequest` - If there is an error in the upload process.
///
/// # Details
///
/// This route handles the release of a new version of an application by:
/// 1. Uploading the provided artifact to the build artifacts list.
/// 2. Adding the artifact to the list of build jobs for the Forge instances to pick up and process.
///
/// The actual implementation of the release process is delegated to the `helpers::release::release`
/// function, as it is quite extensive.
#[post(
    "/apps/<app_id>/releases/<release_version>/upload",
    format = "multipart/form-data",
    data = "<data>"
)]
pub async fn release(
    app_id: String,
    release_version: String,
    content_type: &ContentType,
    data: Data<'_>,
) -> Result<Status, Status> {
    // See if the app exists in DB
    // If not create new app and return app ID
    // If so we need to fetch the existing app ID
    //Create the build recrd in builds table using the app ID

    // Accept the release tarball and save it to the filesystem

    super::helpers::release::release(app_id, release_version, content_type, data).await
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/audit_log.rs:

use crate::db::v1::queries as db;
use rocket::get;
use rocket::post;
use rocket::serde::json::Json;
use rocket::State;
use sqlx::MySql;

#[post("/audit_log", format = "json", data = "<audit_log>")]
pub async fn create_audit_log(
    pool: &State<sqlx::Pool<MySql>>,
    audit_log: Json<crate::db::v1::tables::AuditLog>,
) -> Json<crate::db::v1::tables::AuditLog> {
    let audit_log_result = db::audit_log::create_audit_log(
        pool,
        audit_log.user_id,
        audit_log.org_id,
        &audit_log.action,
        &audit_log.resource_type,
        //TODO: We should look into not cloning this in the future if possible
        audit_log.resource_id.clone(),
    )
    .await
    .unwrap();

    Json(audit_log_result)
}

#[get("/audit_logs?<page>&<per_page>")]
pub async fn list_audit_logs(
    pool: &State<sqlx::Pool<MySql>>,
    page: Option<u32>,
    per_page: Option<u32>,
) -> Json<Vec<crate::db::v1::tables::AuditLog>> {
    let page: i64 = page.unwrap_or(1).into();
    let per_page: i64 = per_page.unwrap_or(10).into();

    let audit_logs = db::audit_log::list_audit_logs_paginated(pool, per_page, page)
        .await
        .unwrap();

    Json(audit_logs)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/builds.rs:

use crate::db::tables::Build;
use crate::db::v1::queries as db;
use rocket::http::Status;
use rocket::serde::json::Json;
use rocket::{delete, get, http::ContentType, post, put, Data, State};
use sqlx::MySql;

// List all builds (Paginated)
#[get("/builds?<page>&<per_page>")]
pub async fn list_builds(
    pool: &State<sqlx::Pool<MySql>>,
    page: Option<u32>,
    per_page: Option<u32>,
) -> Json<Vec<Build>> {
    let page: i64 = page.unwrap_or(1).into();
    let per_page: i64 = per_page.unwrap_or(10).into();

    let builds = db::build::list_builds_paginated(pool, per_page, page)
        .await
        .unwrap();

    Json(builds)
}

// List builds for a specific app (paginated)
#[get("/apps/<app_id>/builds?<page>&<per_page>")]
pub async fn list_builds_for_app(
    pool: &State<sqlx::Pool<MySql>>,
    app_id: i64,
    page: Option<u32>,
    per_page: Option<u32>,
) -> Json<Vec<Build>> {
    let page: i64 = page.unwrap_or(1).into();
    let per_page: i64 = per_page.unwrap_or(10).into();
    let offset = (page - 1) * per_page;

    let builds = db::build::list_builds_for_app_paginated(pool, app_id, per_page, offset)
        .await
        .unwrap();

    Json(builds)
}

// Get a build by ID
#[get("/builds/<build_id>")]
pub async fn get_build(pool: &State<sqlx::Pool<MySql>>, build_id: i64) -> Json<Build> {
    let build = db::build::get_build_by_id(pool, build_id).await.unwrap();

    Json(build)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/deploy.rs:

use rocket::get;
use rocket::http::Status;
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
pub struct DeployPermissions {
    max_file_count: u64,
}
impl Default for DeployPermissions {
    fn default() -> Self {
        Self {
            max_file_count: 45000000,
        }
    }
}
//TODO: replace with proxy
#[get("/deploy/permissions")]
pub fn deploy_permissions() -> Result<rocket::serde::json::Json<DeployPermissions>, Status> {
    Ok(rocket::serde::json::Json(DeployPermissions::default()))
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/helpers/mod.rs:

pub mod release;
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/helpers/release.rs:

use rocket::data::Data;
use rocket::http::ContentType;
use rocket::http::Status;
use rocket_multipart_form_data::{
    MultipartFormData, MultipartFormDataField, MultipartFormDataOptions,
};
use std::fs;

pub async fn release<'a>(
    app_id: String,
    release_version: String,
    content_type: &ContentType,
    data: Data<'a>,
) -> Result<Status, Status> {
    println!("Starting deploy handler");
    println!("Content-Type: {:?}", content_type);

    println!("Build started for app: {:#?}", app_id);

    let mut options = MultipartFormDataOptions::new();

    // Add multiple possible field names to help debug
    options
        .allowed_fields
        .push(MultipartFormDataField::file("media").size_limit(5 * 1024 * 1024 * 1024));
    options
        .allowed_fields
        .push(MultipartFormDataField::file("file").size_limit(5 * 1024 * 1024 * 1024));
    options
        .allowed_fields
        .push(MultipartFormDataField::file("upload").size_limit(5 * 1024 * 1024 * 1024));

    // Parse form data with detailed error handling
    let form_data = match MultipartFormData::parse(content_type, data, options).await {
        Ok(form) => {
            println!("Successfully parsed form data");
            form
        }
        Err(e) => {
            println!("Error parsing form data: {:?}", e);
            return Err(Status::new(400));
        }
    };

    // Print ALL available fields for debugging
    println!("Available fields in form_data:");
    println!("Raw fields: {:#?}", form_data.raw);
    println!("Text fields: {:#?}", form_data.texts);
    println!("Files: {:#?}", form_data.files);

    // Check each possible file field for compatibility with CLI and third-party tools
    for field_name in ["media", "file", "upload"] {
        // if the field is found to have data accept the file and save it
        if let Some(files) = form_data.files.get(field_name) {
            println!("Found files in field '{}': {:?}", field_name, files);

            // Check if the file is valid, if so, process it
            if let Some(file) = files.first() {
                println!("Processing file:");
                println!("  Path: {:?}", file.path);
                println!("  Filename: {:?}", file.file_name);
                println!("  Content-Type: {:?}", file.content_type);

                let mut release_version = release_version.clone();

                // Create App directory
                if release_version.is_empty() {
                    release_version = uuid::Uuid::new_v4().to_string();
                }

                // Handle the case where the directory does not exist
                match fs::create_dir_all(format!("./Apps/{}/{}", app_id, release_version)) {
                    Ok(_) => {
                        let dir = std::path::PathBuf::from(format!(
                            "./Apps/{}/{}",
                            app_id, release_version
                        ));
                        let canon_dir = dir.canonicalize().unwrap();
                        log::info!("Created Directory at {}", canon_dir.display())
                    }
                    Err(_) => {
                        return Err::<Status, Status>(Status::new(500));
                    }
                }

                // Copy file with size verification
                let source_size = fs::metadata(&file.path)
                    .map_err(|_| Err::<Status, Status>(Status::new(500)))
                    .unwrap()
                    .len();

                println!("Source file size: {} bytes", source_size);

                match fs::copy(
                    &file.path,
                    format!("./Apps/{}/{}/release.tar.gz", app_id, release_version),
                ) {
                    Ok(bytes_written) => {
                        println!("Successfully wrote {} bytes", bytes_written);
                        if bytes_written == source_size {
                            return Ok(Status::new(200));
                        } else {
                            return Err(Status::new(500));
                        }
                    }
                    Err(e) => {
                        println!("Error copying file: {:?}", e);
                        return Err(Status::new(500));
                    }
                }
            } else {
                println!("No valid file found in request");
                return Err(Status::new(500));
            }
        }
    }
    Ok::<Status, Status>(Status::new(200))
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/instances.rs:

use crate::db::v1::tables::Instance;
use rocket::get;
use rocket::serde::json::Json;
use rocket::State;
use sqlx::MySql;

use crate::db::v1::queries::{self as db};

// List all applications
#[get("/apps/<app_id>/instances")]
pub async fn list_instances(pool: &State<sqlx::Pool<MySql>>, app_id: i64) -> Json<Vec<Instance>> {
    let instances = db::instance::list_instances(pool, app_id).await.unwrap();
    println!("Found {} instances", instances.len());
    let instances_vec: Vec<Instance> = instances.into_iter().collect();
    println!("Returning {} apps", instances_vec.len());
    Json(instances_vec)
}

// Get an instance by ID
#[get("/instances/<instance_id>")]
pub async fn get_instance(pool: &State<sqlx::Pool<MySql>>, instance_id: i64) -> Json<Instance> {
    let instance = db::instance::get_instance_by_id(pool, instance_id)
        .await
        .unwrap();
    println!("Found instance: {:?}", instance);
    Json(instance)
}

// Create a new instance
// NOTE: While this technically works we do not enable the endpoint in the API bacause you are meant to use the scaling tools to create instances

//   #[post("/app/<app_id>/instances")]
//   pub async fn create_instance(pool: &State<sqlx::Pool<MySql>>, app_id: i64, data: Json<CreateInstanceRequest>) -> Status {
//       let instance = db::instance::create_instance(pool, app_id, data.name.clone(), data.memory, data.cpu).await.unwrap();
//       println!("Created instance: {:?}", instance);
//       Status::Created
//   }

// Delete an instance
// NOTE: While this technically works we do not enable the endpoint in the API bacause you are meant to use the scaling tools to delete instances

//   #[delete("/instances/<instance_id>")]
//   pub async fn delete_instance(pool: &State<sqlx::Pool<MySql>>, instance_id: i64) -> Status {
//       let instance = db::instance::delete_instance(pool, instance_id).await.unwrap();
//       println!("Deleted instance: {:?}", instance);
//       Status::Ok
//   }
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/metadata.rs:

use crate::db::v1::queries as db;
use rocket::{get, post, State};
use sqlx::MySql;

#[get("/meta/<key>")]
pub async fn get_meta_value(
    pool: &State<sqlx::Pool<MySql>>,
    key: String,
) -> (rocket::http::Status, String) {
    let result = db::metadata::get_meta_value(pool, &key).await;
    match result {
        Ok(value) => (rocket::http::Status::Ok, value),
        Err(e) => (rocket::http::Status::NotFound, format!("{e:#}")),
    }
}

#[post("/meta/<key>", format = "json", data = "<value>")]
pub async fn set_meta_value(
    pool: &State<sqlx::Pool<MySql>>,
    key: String,
    value: String,
) -> (rocket::http::Status, String) {
    let result = db::metadata::set_meta_value(&**pool, &key, &value).await;
    match result {
        Ok(_) => (
            rocket::http::Status::Ok,
            "Meta value has been successfully set".to_string(),
        ),
        Err(e) => (rocket::http::Status::InternalServerError, format!("{e:#}")),
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/mod.rs:

use rocket::routes;

pub mod apps;
pub mod audit_log;
pub mod builds;
pub mod deploy;
pub mod helpers;
pub mod instances;
pub mod metadata;
pub mod permissions;
pub mod regions;
pub mod users;
//pub mod deployments;

use apps::*;
use audit_log::*;
use builds::*;
use deploy::*;
//use deployments::*;
use instances::*;
use metadata::*;
use permissions::*;
use regions::*;
use users::*;

pub fn routes() -> Vec<rocket::Route> {
    routes![
        // apps
        get_app,
        list_apps,
        create_app,
        release,
        delete_app,
        scale_app,
        start_app,
        stop_app,
        get_app_stats,
        update_app,
        // instances
        list_instances,
        get_instance,
        // deploy
        deploy_permissions,
        // users
        handle_create_user,
        handle_login,
        // permissions
        list_permission,
        get_permission_by_id,
        create_permission,
        delete_permission,
        // update_permission,

        // metadata
        get_meta_value,
        set_meta_value,
        // audit log
        create_audit_log,
        list_audit_logs,
        //Builds
        list_builds,
        list_builds_for_app,
        get_build,
        // regions
        list_regions, // get_region,
                      // delete_region,
                      // create_region,
                      // update_region

                      // deployments
                      //list_deployments
    ]
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/permissions.rs:

use crate::db::v1::queries as db;
use crate::db::v1::tables;
use rocket::{delete, get, post, serde::json::Json, State};
use sqlx::MySql;
// #[post("/app")]

// pub async fn update_permission() {

// }
#[get("/permissions/<id>")]
pub async fn get_permission_by_id(
    pool: &State<sqlx::Pool<MySql>>,
    id: i64,
) -> Json<tables::Permission> {
    let permission = db::permission::get_permission_by_id(pool, id)
        .await
        .unwrap();

    Json(permission)
}

#[get("/permissions")]
pub async fn list_permission(pool: &State<sqlx::Pool<MySql>>) -> Json<Vec<tables::Permission>> {
    let permissions = db::permission::list_permissions(pool).await.unwrap();

    Json(permissions)
}
#[post("/permissions", format = "json", data = "<permission>")]
pub async fn create_permission(
    pool: &State<sqlx::Pool<MySql>>,
    permission: Json<tables::Permission>,
) -> Json<tables::Permission> {
    let permission = db::permission::create_permission(
        pool,
        &permission.name,
        permission.description.clone(),
        permission.resource_type.clone().unwrap(),
    )
    .await
    .unwrap();
    Json(permission)
}

#[delete("/permissions/<id>")]
pub async fn delete_permission(
    pool: &State<sqlx::Pool<MySql>>,
    id: i64,
) -> (rocket::http::Status, String) {
    let result = db::permission::delete_permission(pool, id);
    match result.await {
        Ok(_) => (
            rocket::http::Status::Ok,
            "Permission has been successfully deleted".to_string(),
        ),
        Err(e) => (rocket::http::Status::InternalServerError, format!("{e:#}")),
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/regions.rs:

use crate::db::tables::Region;
use crate::db::v1::queries as db;
use rocket::http::Status;
use rocket::serde::json::{json, Json, Value};
use rocket::{delete, get, http::ContentType, post, put, Data, State};
use serde::{Deserialize, Serialize};
use sqlx::MySql;
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::RwLock;

#[derive(Debug, Serialize, Deserialize)]
pub struct CreateRegionRequest {
    /// The name of the region, e.g. 'us-east-1'
    name: String,
    /// A human-friendly name for the region, e.g. 'US East'
    display_name: String,
    /// What provider is responsible for this region? eg. 'kubernetes', 'docker', 'aws', 'gcp', 'azure', 'detee'
    provider: String,
    /// What does your cloud provicer call this region? e.g. 'us-east-1'
    provider_region: Option<String>,
    /// Country / State / province / City in which the data center is located
    location: Option<String>,
    /// Coordinates for the region, can be used for geolocation or mapping
    coordinates: Option<String>, // Will need conversion to POINT in DB layer
    /// The status of the region, can be used to indicate if the region is usable or not
    status: Option<String>, // ENUM('active', 'maintenance', 'offline', 'deprecated')
    /// Can be used to indicate if the region is visible and usable to all orgs
    is_public: Option<bool>,
    /// If you have multiple types of regions, for certain kinds of compute optimization
    class: Option<String>,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct UpdateRegionRequest {
    name: String,
    description: String,
    url: String,
    org_id: i64,
}

// List all regions paginated
#[get("/regions?<page>&<per_page>")]
pub async fn list_regions(
    pool: &State<sqlx::Pool<MySql>>,
    page: Option<i64>,
    per_page: Option<i64>,
) -> Json<Vec<Region>> {
    let regions = db::region::list_regions(pool, page, per_page)
        .await
        .unwrap();
    println!("Found {} regions", regions.len());
    let regions_vec: Vec<Region> = regions.into_iter().collect();
    println!("Returning {} regions", regions_vec.len());
    Json(regions_vec)
}

// TODO: (@tristanpoland) Fix these API endpoints to accept the correct data and pass it through to the query engine

// // Get a single region by ID
// #[get("/regions/<id>")]
// pub async fn get_region(id: String, pool: &State<sqlx::
// Pool<MySql>>) -> Result<Json<Region>, Status> {
//     let region = db::region::get_region_by_id(pool, &id).await.unwrap();
//     match region {
//         Some(region) => Ok(Json(region)),
//         None => Err(Status::NotFound),
//     }
// }
//
// // Create a new region
// #[post("/regions", format = "json", data = "<region_request>")]
// pub async fn create_region(
//     region_request: Json<CreateRegionRequest>,
//     pool: &State<sqlx::Pool<MySql>>
// ) -> Result<Json<Region>, Status> {
//     let region = db::region::create_region(
//         pool,
//         &region_request.name,
//         &region_request.description,
//         &region_request.url,
//         &region_request.org_id
//     ).await;
//     match region {
//         Ok(region) => Ok(Json(region)),
//         Err(_) => Err(Status::InternalServerError),
//     }
// }
//
// // Update an existing region
// #[put("/regions/<id>", format = "json", data = "<region_request>")]
// pub async fn update_region(
//     id: String,
//     region_request: Json<UpdateRegionRequest>,
//     pool: &State<sqlx::Pool<MySql>>
// )-> Result<Json<Region>, Status> {
//     let region = db::region::update_region(
//         pool,
//         &id,
//         &region_request.name,
//         &region_request.description,
//         &region_request.url,
//         &region_request.org_id
//     ).await;
//     match region {
//         Ok(region) => Ok(Json(region)),
//         Err(_) => Err(Status::InternalServerError),
//     }
// }
//
// // Delete a region
// #[delete("/regions/<id>")]
// pub async fn delete_region(id: String, pool: &State<sqlx::
// Pool<MySql>>) -> Result<Status, Status> {
//     let result = db::region::delete_region(pool, &id).await;
//     match result {
//         Ok(_) => Ok(Status::NoContent),
//         Err(_) => Err(Status::InternalServerError),
//     }
// }
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/users.rs:

use super::super::super::db::v1::queries::user::{create_user, login_user};
use log;
use rand::rngs::OsRng;
use rand::Rng;
use rocket::http::Status;
use rocket::post;
use rocket::response::status::Custom;
use rocket::State;
use sha2::{Digest, Sha256};
use sqlx::mysql::MySqlPool as Pool;

#[post("/users/create", data = "<data>")]
pub async fn handle_create_user(pool: &State<Pool>, data: String) -> Custom<String> {
    let data = match serde_json::from_str::<serde_json::Value>(&data) {
        Ok(d) => d,
        Err(_) => return Custom(Status::BadRequest, String::from("Not a valid JSON object")),
    };

    let username = match data.get("username").and_then(|u| u.as_str()) {
        Some(u) => u,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Username is required and must be a string"),
            )
        }
    };

    let password = match data.get("password").and_then(|p| p.as_str()) {
        Some(p) => p,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Password is required and must be a string"),
            )
        }
    };

    let email = match data.get("email").and_then(|e| e.as_str()) {
        Some(e) => e,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Email is required and must be a string"),
            )
        }
    };

    let active = match data.get("active").and_then(|a| a.as_u64()) {
        Some(a) => a as i32,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Active status is required and must be a number"),
            )
        }
    };

    let mut rng = OsRng;
    let salt: [u8; 16] = rng.gen();
    let salted = format!("{}{}", password, hex::encode(salt));
    let mut hasher = Sha256::new();
    hasher.update(salted.as_bytes());
    let password_hash = hex::encode(hasher.finalize());

    match create_user(pool, username, &password_hash, email, &active.to_string()).await {
        Ok(_) => Custom(Status::Ok, String::from("User created successfully")),
        Err(e) => {
            log::error!("Error creating user: {}", e);
            Custom(
                Status::InternalServerError,
                String::from("Error creating user"),
            )
        }
    }
}

#[post("/users/login", data = "<data>")]
pub async fn handle_login(pool: &State<Pool>, data: String) -> Custom<String> {
    let data = match serde_json::from_str::<serde_json::Value>(&data) {
        Ok(d) => d,
        Err(_) => return Custom(Status::BadRequest, String::from("Not a valid JSON object")),
    };

    let email = match data.get("email").and_then(|e| e.as_str()) {
        Some(e) => e,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Email is required and must be a string"),
            )
        }
    };

    let password = match data.get("password").and_then(|p| p.as_str()) {
        Some(p) => p,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Password is required and must be a string"),
            )
        }
    };

    // Note: You'll need to implement the actual login_user function in your queries module
    match login_user(pool, email, password).await {
        Ok(user) => Custom(Status::Ok, format!("Login successful: {:?}", user)),
        Err(e) => {
            log::error!("Error logging in user: {}", e);
            Custom(
                Status::InternalServerError,
                String::from("Error logging in user"),
            )
        }
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v2/mod.rs:

// To be designed
## Public Items

/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/mod.rs:

pub mod v1;
pub mod v2;
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/apps.rs:

use crate::db::tables::App;
use crate::db::v1::queries as db;
use rocket::http::Status;
use rocket::serde::json::{json, Json, Value};
use rocket::{delete, get, http::ContentType, post, put, Data, State};
use serde::{Deserialize, Serialize};
use sqlx::MySql;
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::RwLock;

// Types
#[derive(Debug, Serialize, Deserialize, Clone)]
pub struct Application {
    id: String,
    name: String,
    owner: String,
    instances: i64,
    memory: i64, // in MB
    status: String,
    created_at: chrono::DateTime<chrono::Utc>,
    updated_at: chrono::DateTime<chrono::Utc>,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct ScaleRequest {
    instances: i32,
    memory: i32,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct AppStats {
    cpu_usage: f64,
    memory_usage: i64,
    disk_usage: i64,
    requests_per_second: f64,
    response_time_ms: i64,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct CreateAppRequest {
    name: String,
    memory: i64,
    instances: i64,
    org_id: i64,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct UpdateAppRequest {
    name: String,
    memory: i64,
    instances: i64,
    org_id: i64,
}

// State management
type AppStore = Arc<RwLock<HashMap<String, Application>>>;

// List all applications
#[get("/apps?<page>&<per_page>")]
pub async fn list_apps(
    page: i64,
    per_page: i64,
    pool: &State<sqlx::Pool<MySql>>,
) -> Json<Vec<App>> {
    let apps = db::app::list_apps(pool, page, per_page).await.unwrap();
    println!("Found {} apps", apps.len());
    let apps_vec: Vec<App> = apps.into_iter().collect();
    println!("Returning {} apps", apps_vec.len());
    Json(apps_vec)
}

// Get specific application
#[get("/apps/<app_id>")]
pub async fn get_app(app_id: i64, pool: &State<sqlx::Pool<MySql>>) -> Option<Json<App>> {
    let app_result = db::app::get_app_by_id(pool, app_id).await;
    let app: Option<App> = match app_result {
        Ok(app) => Some(app),
        Err(_) => {
            println!(
                "Client requested app: {} but the app could not be found by the DB query",
                app_id
            );
            None
        }
    };
    app.map(Json)
}

// Create new application
#[post("/apps", format = "json", data = "<app_request>")]
pub async fn create_app(
    app_request: Json<CreateAppRequest>,
    pool: &State<sqlx::Pool<MySql>>,
) -> Json<App> {
    // let mut apps = store.write().await;

    let app = db::app::create_app(
        pool,
        &app_request.name,
        app_request.org_id,
        None,
        None,
        None,
        None,
    )
    .await
    .unwrap();
    Json(app)
}

#[post("/apps/<app_id>", format = "json", data = "<app_request>")]
pub async fn update_app(
    app_request: Json<UpdateAppRequest>,
    pool: &State<sqlx::Pool<MySql>>,
    app_id: i64,
) -> Json<App> {
    let app = db::app::update_app(
        pool,
        app_id,
        Some(&app_request.name),
        None,
        None,
        None,
        None,
        None,
    )
    .await
    .unwrap();

    Json(app)
}

// Get application statistics
#[get("/apps/<app_id>/stats")]
pub async fn get_app_stats(app_id: String, pool: &State<sqlx::Pool<MySql>>) -> Json<AppStats> {
    let app_stats = AppStats {
        cpu_usage: 0.0,
        memory_usage: 0,
        disk_usage: 0,
        requests_per_second: 0.0,
        response_time_ms: 0,
    };
    Json(app_stats)
}

// Start application
#[put("/apps/<app_id>/start")]
pub async fn start_app(app_id: String) -> Option<Json<Application>> {
    todo!()
}

// Stop application
#[put("/apps/<app_id>/stop")]
pub async fn stop_app(app_id: String) -> Option<Json<Application>> {
    todo!()
}

// Scale application
#[put("/apps/<app_id>/scale", format = "json", data = "<scale>")]
pub async fn scale_app(app_id: String, scale: Json<ScaleRequest>) -> Option<Json<Application>> {
    todo!()
}

// Delete application
#[delete("/apps/<app_id>")]
pub async fn delete_app(
    app_id: String,
    pool: &State<sqlx::Pool<MySql>>,
) -> Result<Json<Value>, (rocket::http::Status, String)> {
    match app_id.parse::<i64>() {
        Ok(id) => {
            db::app::delete_app(pool, id).await.unwrap();
            Ok(Json(json!({ "status": "deleted" })))
        }
        Err(e) => {
            let code = rocket::http::Status::Ok;
            Err((code, format!("{e}")))
        }
    }
}

/// Releases a new version of the target application by uploading an artifact.
///
/// # Arguments
///
/// * `content_type` - The content type of the data being uploaded.
/// * `data` - The data stream of the artifact being uploaded.
///
/// # Returns
///
/// * `Status::Ok` - If the artifact is successfully uploaded and added to the build jobs list.
/// * `Status::BadRequest` - If there is an error in the upload process.
///
/// # Details
///
/// This route handles the release of a new version of an application by:
/// 1. Uploading the provided artifact to the build artifacts list.
/// 2. Adding the artifact to the list of build jobs for the Forge instances to pick up and process.
///
/// The actual implementation of the release process is delegated to the `helpers::release::release`
/// function, as it is quite extensive.
#[post(
    "/apps/<app_id>/releases/<release_version>/upload",
    format = "multipart/form-data",
    data = "<data>"
)]
pub async fn release(
    app_id: String,
    release_version: String,
    content_type: &ContentType,
    data: Data<'_>,
) -> Result<Status, Status> {
    // See if the app exists in DB
    // If not create new app and return app ID
    // If so we need to fetch the existing app ID
    //Create the build recrd in builds table using the app ID

    // Accept the release tarball and save it to the filesystem

    super::helpers::release::release(app_id, release_version, content_type, data).await
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/audit_log.rs:

use crate::db::v1::queries as db;
use rocket::get;
use rocket::post;
use rocket::serde::json::Json;
use rocket::State;
use sqlx::MySql;

#[post("/audit_log", format = "json", data = "<audit_log>")]
pub async fn create_audit_log(
    pool: &State<sqlx::Pool<MySql>>,
    audit_log: Json<crate::db::v1::tables::AuditLog>,
) -> Json<crate::db::v1::tables::AuditLog> {
    let audit_log_result = db::audit_log::create_audit_log(
        pool,
        audit_log.user_id,
        audit_log.org_id,
        &audit_log.action,
        &audit_log.resource_type,
        //TODO: We should look into not cloning this in the future if possible
        audit_log.resource_id.clone(),
    )
    .await
    .unwrap();

    Json(audit_log_result)
}

#[get("/audit_logs?<page>&<per_page>")]
pub async fn list_audit_logs(
    pool: &State<sqlx::Pool<MySql>>,
    page: Option<u32>,
    per_page: Option<u32>,
) -> Json<Vec<crate::db::v1::tables::AuditLog>> {
    let page: i64 = page.unwrap_or(1).into();
    let per_page: i64 = per_page.unwrap_or(10).into();

    let audit_logs = db::audit_log::list_audit_logs_paginated(pool, per_page, page)
        .await
        .unwrap();

    Json(audit_logs)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/builds.rs:

use crate::db::tables::Build;
use crate::db::v1::queries as db;
use rocket::http::Status;
use rocket::serde::json::Json;
use rocket::{delete, get, http::ContentType, post, put, Data, State};
use sqlx::MySql;

// List all builds (Paginated)
#[get("/builds?<page>&<per_page>")]
pub async fn list_builds(
    pool: &State<sqlx::Pool<MySql>>,
    page: Option<u32>,
    per_page: Option<u32>,
) -> Json<Vec<Build>> {
    let page: i64 = page.unwrap_or(1).into();
    let per_page: i64 = per_page.unwrap_or(10).into();

    let builds = db::build::list_builds_paginated(pool, per_page, page)
        .await
        .unwrap();

    Json(builds)
}

// List builds for a specific app (paginated)
#[get("/apps/<app_id>/builds?<page>&<per_page>")]
pub async fn list_builds_for_app(
    pool: &State<sqlx::Pool<MySql>>,
    app_id: i64,
    page: Option<u32>,
    per_page: Option<u32>,
) -> Json<Vec<Build>> {
    let page: i64 = page.unwrap_or(1).into();
    let per_page: i64 = per_page.unwrap_or(10).into();
    let offset = (page - 1) * per_page;

    let builds = db::build::list_builds_for_app_paginated(pool, app_id, per_page, offset)
        .await
        .unwrap();

    Json(builds)
}

// Get a build by ID
#[get("/builds/<build_id>")]
pub async fn get_build(pool: &State<sqlx::Pool<MySql>>, build_id: i64) -> Json<Build> {
    let build = db::build::get_build_by_id(pool, build_id).await.unwrap();

    Json(build)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/deploy.rs:

use rocket::get;
use rocket::http::Status;
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
pub struct DeployPermissions {
    max_file_count: u64,
}
impl Default for DeployPermissions {
    fn default() -> Self {
        Self {
            max_file_count: 45000000,
        }
    }
}
//TODO: replace with proxy
#[get("/deploy/permissions")]
pub fn deploy_permissions() -> Result<rocket::serde::json::Json<DeployPermissions>, Status> {
    Ok(rocket::serde::json::Json(DeployPermissions::default()))
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/helpers/mod.rs:

pub mod release;
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/helpers/release.rs:

use rocket::data::Data;
use rocket::http::ContentType;
use rocket::http::Status;
use rocket_multipart_form_data::{
    MultipartFormData, MultipartFormDataField, MultipartFormDataOptions,
};
use std::fs;

pub async fn release<'a>(
    app_id: String,
    release_version: String,
    content_type: &ContentType,
    data: Data<'a>,
) -> Result<Status, Status> {
    println!("Starting deploy handler");
    println!("Content-Type: {:?}", content_type);

    println!("Build started for app: {:#?}", app_id);

    let mut options = MultipartFormDataOptions::new();

    // Add multiple possible field names to help debug
    options
        .allowed_fields
        .push(MultipartFormDataField::file("media").size_limit(5 * 1024 * 1024 * 1024));
    options
        .allowed_fields
        .push(MultipartFormDataField::file("file").size_limit(5 * 1024 * 1024 * 1024));
    options
        .allowed_fields
        .push(MultipartFormDataField::file("upload").size_limit(5 * 1024 * 1024 * 1024));

    // Parse form data with detailed error handling
    let form_data = match MultipartFormData::parse(content_type, data, options).await {
        Ok(form) => {
            println!("Successfully parsed form data");
            form
        }
        Err(e) => {
            println!("Error parsing form data: {:?}", e);
            return Err(Status::new(400));
        }
    };

    // Print ALL available fields for debugging
    println!("Available fields in form_data:");
    println!("Raw fields: {:#?}", form_data.raw);
    println!("Text fields: {:#?}", form_data.texts);
    println!("Files: {:#?}", form_data.files);

    // Check each possible file field for compatibility with CLI and third-party tools
    for field_name in ["media", "file", "upload"] {
        // if the field is found to have data accept the file and save it
        if let Some(files) = form_data.files.get(field_name) {
            println!("Found files in field '{}': {:?}", field_name, files);

            // Check if the file is valid, if so, process it
            if let Some(file) = files.first() {
                println!("Processing file:");
                println!("  Path: {:?}", file.path);
                println!("  Filename: {:?}", file.file_name);
                println!("  Content-Type: {:?}", file.content_type);

                let mut release_version = release_version.clone();

                // Create App directory
                if release_version.is_empty() {
                    release_version = uuid::Uuid::new_v4().to_string();
                }

                // Handle the case where the directory does not exist
                match fs::create_dir_all(format!("./Apps/{}/{}", app_id, release_version)) {
                    Ok(_) => {
                        let dir = std::path::PathBuf::from(format!(
                            "./Apps/{}/{}",
                            app_id, release_version
                        ));
                        let canon_dir = dir.canonicalize().unwrap();
                        log::info!("Created Directory at {}", canon_dir.display())
                    }
                    Err(_) => {
                        return Err::<Status, Status>(Status::new(500));
                    }
                }

                // Copy file with size verification
                let source_size = fs::metadata(&file.path)
                    .map_err(|_| Err::<Status, Status>(Status::new(500)))
                    .unwrap()
                    .len();

                println!("Source file size: {} bytes", source_size);

                match fs::copy(
                    &file.path,
                    format!("./Apps/{}/{}/release.tar.gz", app_id, release_version),
                ) {
                    Ok(bytes_written) => {
                        println!("Successfully wrote {} bytes", bytes_written);
                        if bytes_written == source_size {
                            return Ok(Status::new(200));
                        } else {
                            return Err(Status::new(500));
                        }
                    }
                    Err(e) => {
                        println!("Error copying file: {:?}", e);
                        return Err(Status::new(500));
                    }
                }
            } else {
                println!("No valid file found in request");
                return Err(Status::new(500));
            }
        }
    }
    Ok::<Status, Status>(Status::new(200))
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/instances.rs:

use crate::db::v1::tables::Instance;
use rocket::get;
use rocket::serde::json::Json;
use rocket::State;
use sqlx::MySql;

use crate::db::v1::queries::{self as db};

// List all applications
#[get("/apps/<app_id>/instances")]
pub async fn list_instances(pool: &State<sqlx::Pool<MySql>>, app_id: i64) -> Json<Vec<Instance>> {
    let instances = db::instance::list_instances(pool, app_id).await.unwrap();
    println!("Found {} instances", instances.len());
    let instances_vec: Vec<Instance> = instances.into_iter().collect();
    println!("Returning {} apps", instances_vec.len());
    Json(instances_vec)
}

// Get an instance by ID
#[get("/instances/<instance_id>")]
pub async fn get_instance(pool: &State<sqlx::Pool<MySql>>, instance_id: i64) -> Json<Instance> {
    let instance = db::instance::get_instance_by_id(pool, instance_id)
        .await
        .unwrap();
    println!("Found instance: {:?}", instance);
    Json(instance)
}

// Create a new instance
// NOTE: While this technically works we do not enable the endpoint in the API bacause you are meant to use the scaling tools to create instances

//   #[post("/app/<app_id>/instances")]
//   pub async fn create_instance(pool: &State<sqlx::Pool<MySql>>, app_id: i64, data: Json<CreateInstanceRequest>) -> Status {
//       let instance = db::instance::create_instance(pool, app_id, data.name.clone(), data.memory, data.cpu).await.unwrap();
//       println!("Created instance: {:?}", instance);
//       Status::Created
//   }

// Delete an instance
// NOTE: While this technically works we do not enable the endpoint in the API bacause you are meant to use the scaling tools to delete instances

//   #[delete("/instances/<instance_id>")]
//   pub async fn delete_instance(pool: &State<sqlx::Pool<MySql>>, instance_id: i64) -> Status {
//       let instance = db::instance::delete_instance(pool, instance_id).await.unwrap();
//       println!("Deleted instance: {:?}", instance);
//       Status::Ok
//   }
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/metadata.rs:

use crate::db::v1::queries as db;
use rocket::{get, post, State};
use sqlx::MySql;

#[get("/meta/<key>")]
pub async fn get_meta_value(
    pool: &State<sqlx::Pool<MySql>>,
    key: String,
) -> (rocket::http::Status, String) {
    let result = db::metadata::get_meta_value(pool, &key).await;
    match result {
        Ok(value) => (rocket::http::Status::Ok, value),
        Err(e) => (rocket::http::Status::NotFound, format!("{e:#}")),
    }
}

#[post("/meta/<key>", format = "json", data = "<value>")]
pub async fn set_meta_value(
    pool: &State<sqlx::Pool<MySql>>,
    key: String,
    value: String,
) -> (rocket::http::Status, String) {
    let result = db::metadata::set_meta_value(&**pool, &key, &value).await;
    match result {
        Ok(_) => (
            rocket::http::Status::Ok,
            "Meta value has been successfully set".to_string(),
        ),
        Err(e) => (rocket::http::Status::InternalServerError, format!("{e:#}")),
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/mod.rs:

use rocket::routes;

pub mod apps;
pub mod audit_log;
pub mod builds;
pub mod deploy;
pub mod helpers;
pub mod instances;
pub mod metadata;
pub mod permissions;
pub mod regions;
pub mod users;
//pub mod deployments;

use apps::*;
use audit_log::*;
use builds::*;
use deploy::*;
//use deployments::*;
use instances::*;
use metadata::*;
use permissions::*;
use regions::*;
use users::*;

pub fn routes() -> Vec<rocket::Route> {
    routes![
        // apps
        get_app,
        list_apps,
        create_app,
        release,
        delete_app,
        scale_app,
        start_app,
        stop_app,
        get_app_stats,
        update_app,
        // instances
        list_instances,
        get_instance,
        // deploy
        deploy_permissions,
        // users
        handle_create_user,
        handle_login,
        // permissions
        list_permission,
        get_permission_by_id,
        create_permission,
        delete_permission,
        // update_permission,

        // metadata
        get_meta_value,
        set_meta_value,
        // audit log
        create_audit_log,
        list_audit_logs,
        //Builds
        list_builds,
        list_builds_for_app,
        get_build,
        // regions
        list_regions, // get_region,
                      // delete_region,
                      // create_region,
                      // update_region

                      // deployments
                      //list_deployments
    ]
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/permissions.rs:

use crate::db::v1::queries as db;
use crate::db::v1::tables;
use rocket::{delete, get, post, serde::json::Json, State};
use sqlx::MySql;
// #[post("/app")]

// pub async fn update_permission() {

// }
#[get("/permissions/<id>")]
pub async fn get_permission_by_id(
    pool: &State<sqlx::Pool<MySql>>,
    id: i64,
) -> Json<tables::Permission> {
    let permission = db::permission::get_permission_by_id(pool, id)
        .await
        .unwrap();

    Json(permission)
}

#[get("/permissions")]
pub async fn list_permission(pool: &State<sqlx::Pool<MySql>>) -> Json<Vec<tables::Permission>> {
    let permissions = db::permission::list_permissions(pool).await.unwrap();

    Json(permissions)
}
#[post("/permissions", format = "json", data = "<permission>")]
pub async fn create_permission(
    pool: &State<sqlx::Pool<MySql>>,
    permission: Json<tables::Permission>,
) -> Json<tables::Permission> {
    let permission = db::permission::create_permission(
        pool,
        &permission.name,
        permission.description.clone(),
        permission.resource_type.clone().unwrap(),
    )
    .await
    .unwrap();
    Json(permission)
}

#[delete("/permissions/<id>")]
pub async fn delete_permission(
    pool: &State<sqlx::Pool<MySql>>,
    id: i64,
) -> (rocket::http::Status, String) {
    let result = db::permission::delete_permission(pool, id);
    match result.await {
        Ok(_) => (
            rocket::http::Status::Ok,
            "Permission has been successfully deleted".to_string(),
        ),
        Err(e) => (rocket::http::Status::InternalServerError, format!("{e:#}")),
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/regions.rs:

use crate::db::tables::Region;
use crate::db::v1::queries as db;
use rocket::http::Status;
use rocket::serde::json::{json, Json, Value};
use rocket::{delete, get, http::ContentType, post, put, Data, State};
use serde::{Deserialize, Serialize};
use sqlx::MySql;
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::RwLock;

#[derive(Debug, Serialize, Deserialize)]
pub struct CreateRegionRequest {
    /// The name of the region, e.g. 'us-east-1'
    name: String,
    /// A human-friendly name for the region, e.g. 'US East'
    display_name: String,
    /// What provider is responsible for this region? eg. 'kubernetes', 'docker', 'aws', 'gcp', 'azure', 'detee'
    provider: String,
    /// What does your cloud provicer call this region? e.g. 'us-east-1'
    provider_region: Option<String>,
    /// Country / State / province / City in which the data center is located
    location: Option<String>,
    /// Coordinates for the region, can be used for geolocation or mapping
    coordinates: Option<String>, // Will need conversion to POINT in DB layer
    /// The status of the region, can be used to indicate if the region is usable or not
    status: Option<String>, // ENUM('active', 'maintenance', 'offline', 'deprecated')
    /// Can be used to indicate if the region is visible and usable to all orgs
    is_public: Option<bool>,
    /// If you have multiple types of regions, for certain kinds of compute optimization
    class: Option<String>,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct UpdateRegionRequest {
    name: String,
    description: String,
    url: String,
    org_id: i64,
}

// List all regions paginated
#[get("/regions?<page>&<per_page>")]
pub async fn list_regions(
    pool: &State<sqlx::Pool<MySql>>,
    page: Option<i64>,
    per_page: Option<i64>,
) -> Json<Vec<Region>> {
    let regions = db::region::list_regions(pool, page, per_page)
        .await
        .unwrap();
    println!("Found {} regions", regions.len());
    let regions_vec: Vec<Region> = regions.into_iter().collect();
    println!("Returning {} regions", regions_vec.len());
    Json(regions_vec)
}

// TODO: (@tristanpoland) Fix these API endpoints to accept the correct data and pass it through to the query engine

// // Get a single region by ID
// #[get("/regions/<id>")]
// pub async fn get_region(id: String, pool: &State<sqlx::
// Pool<MySql>>) -> Result<Json<Region>, Status> {
//     let region = db::region::get_region_by_id(pool, &id).await.unwrap();
//     match region {
//         Some(region) => Ok(Json(region)),
//         None => Err(Status::NotFound),
//     }
// }
//
// // Create a new region
// #[post("/regions", format = "json", data = "<region_request>")]
// pub async fn create_region(
//     region_request: Json<CreateRegionRequest>,
//     pool: &State<sqlx::Pool<MySql>>
// ) -> Result<Json<Region>, Status> {
//     let region = db::region::create_region(
//         pool,
//         &region_request.name,
//         &region_request.description,
//         &region_request.url,
//         &region_request.org_id
//     ).await;
//     match region {
//         Ok(region) => Ok(Json(region)),
//         Err(_) => Err(Status::InternalServerError),
//     }
// }
//
// // Update an existing region
// #[put("/regions/<id>", format = "json", data = "<region_request>")]
// pub async fn update_region(
//     id: String,
//     region_request: Json<UpdateRegionRequest>,
//     pool: &State<sqlx::Pool<MySql>>
// )-> Result<Json<Region>, Status> {
//     let region = db::region::update_region(
//         pool,
//         &id,
//         &region_request.name,
//         &region_request.description,
//         &region_request.url,
//         &region_request.org_id
//     ).await;
//     match region {
//         Ok(region) => Ok(Json(region)),
//         Err(_) => Err(Status::InternalServerError),
//     }
// }
//
// // Delete a region
// #[delete("/regions/<id>")]
// pub async fn delete_region(id: String, pool: &State<sqlx::
// Pool<MySql>>) -> Result<Status, Status> {
//     let result = db::region::delete_region(pool, &id).await;
//     match result {
//         Ok(_) => Ok(Status::NoContent),
//         Err(_) => Err(Status::InternalServerError),
//     }
// }
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v1/users.rs:

use super::super::super::db::v1::queries::user::{create_user, login_user};
use log;
use rand::rngs::OsRng;
use rand::Rng;
use rocket::http::Status;
use rocket::post;
use rocket::response::status::Custom;
use rocket::State;
use sha2::{Digest, Sha256};
use sqlx::mysql::MySqlPool as Pool;

#[post("/users/create", data = "<data>")]
pub async fn handle_create_user(pool: &State<Pool>, data: String) -> Custom<String> {
    let data = match serde_json::from_str::<serde_json::Value>(&data) {
        Ok(d) => d,
        Err(_) => return Custom(Status::BadRequest, String::from("Not a valid JSON object")),
    };

    let username = match data.get("username").and_then(|u| u.as_str()) {
        Some(u) => u,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Username is required and must be a string"),
            )
        }
    };

    let password = match data.get("password").and_then(|p| p.as_str()) {
        Some(p) => p,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Password is required and must be a string"),
            )
        }
    };

    let email = match data.get("email").and_then(|e| e.as_str()) {
        Some(e) => e,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Email is required and must be a string"),
            )
        }
    };

    let active = match data.get("active").and_then(|a| a.as_u64()) {
        Some(a) => a as i32,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Active status is required and must be a number"),
            )
        }
    };

    let mut rng = OsRng;
    let salt: [u8; 16] = rng.gen();
    let salted = format!("{}{}", password, hex::encode(salt));
    let mut hasher = Sha256::new();
    hasher.update(salted.as_bytes());
    let password_hash = hex::encode(hasher.finalize());

    match create_user(pool, username, &password_hash, email, &active.to_string()).await {
        Ok(_) => Custom(Status::Ok, String::from("User created successfully")),
        Err(e) => {
            log::error!("Error creating user: {}", e);
            Custom(
                Status::InternalServerError,
                String::from("Error creating user"),
            )
        }
    }
}

#[post("/users/login", data = "<data>")]
pub async fn handle_login(pool: &State<Pool>, data: String) -> Custom<String> {
    let data = match serde_json::from_str::<serde_json::Value>(&data) {
        Ok(d) => d,
        Err(_) => return Custom(Status::BadRequest, String::from("Not a valid JSON object")),
    };

    let email = match data.get("email").and_then(|e| e.as_str()) {
        Some(e) => e,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Email is required and must be a string"),
            )
        }
    };

    let password = match data.get("password").and_then(|p| p.as_str()) {
        Some(p) => p,
        None => {
            return Custom(
                Status::BadRequest,
                String::from("Password is required and must be a string"),
            )
        }
    };

    // Note: You'll need to implement the actual login_user function in your queries module
    match login_user(pool, email, password).await {
        Ok(user) => Custom(Status::Ok, format!("Login successful: {:?}", user)),
        Err(e) => {
            log::error!("Error logging in user: {}", e);
            Custom(
                Status::InternalServerError,
                String::from("Error logging in user"),
            )
        }
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/api/v2/mod.rs:

// To be designed
