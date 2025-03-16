# main (src)

Path: `src/main.rs`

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
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/cluster.rs:

use colored::Colorize;
use log::debug;
use serde::{Deserialize, Serialize};
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::RwLock;

use crate::state::SharedState;

/// Represents a node in the OmniOrchestrator cluster.
///
/// This structure contains all the necessary information to identify and
/// communicate with a specific node in the distributed system. Each node
/// is uniquely identified by its ID, and contains network location information.
///
/// # Fields
///
/// * `id` - Unique identifier for the node, typically in the format of "address:port"
/// * `port` - The port number that the node is listening on
/// * `address` - The network address of the node for communication
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct NodeInfo {
    /// Unique identifier for the node in the cluster
    pub id: Arc<str>,
    /// Port number the node is listening on
    pub port: u16,
    /// Network address of the node
    pub address: Arc<str>,
}

/// Central manager for cluster operations and node tracking.
///
/// The ClusterManager is responsible for maintaining the state of the entire
/// cluster, including tracking which nodes are currently active, managing node
/// registration and removal, and providing information about the cluster's
/// current composition.
///
/// It uses thread-safe data structures to allow concurrent access from multiple
/// parts of the application, particularly important in a distributed system where
/// node changes can happen at any time.
///
/// # Fields
///
/// * `state` - Shared state that includes information about the current node and cluster
/// * `nodes` - Thread-safe map of all known nodes in the cluster, indexed by their address
#[derive(Debug)]
pub struct ClusterManager {
    /// Shared state containing information about the current node and overall cluster
    pub state: Arc<RwLock<SharedState>>,
    /// Thread-safe map of all nodes in the cluster, keyed by node address
    pub nodes: Arc<RwLock<HashMap<Arc<str>, NodeInfo>>>,
}

impl ClusterManager {
    /// Creates a new instance of the ClusterManager.
    ///
    /// Initializes a new cluster manager with the provided shared state and
    /// an empty nodes map. This is typically called during application startup
    /// to establish the cluster management subsystem.
    ///
    /// # Arguments
    ///
    /// * `state` - Shared state containing information about the current node
    ///
    /// # Returns
    ///
    /// A new ClusterManager instance ready to track and manage cluster nodes
    pub fn new(state: Arc<RwLock<SharedState>>) -> Self {
        Self {
            state,
            nodes: Arc::new(RwLock::new(HashMap::new())),
        }
    }

    /// Registers a new node in the cluster.
    ///
    /// This method adds a node to the cluster's node registry if it doesn't already exist.
    /// After registration, it updates the shared state with the new cluster size.
    /// The method uses colorized output to make debugging in the console easier.
    ///
    /// # Arguments
    ///
    /// * `node` - Information about the node to register
    ///
    /// # Side Effects
    ///
    /// * Updates the internal nodes map if the node is new
    /// * Updates the cluster size in the shared state
    /// * Prints diagnostic information to console
    pub async fn register_node(&self, node: NodeInfo) {
        let node_uid = node.address.clone();
        println!(
            "{}{}",
            "CALLED REGISTER NODE FUNCTION WITH PARAMS OF:"
                .white()
                .on_red()
                .bold(),
            node_uid.green()
        );

        // Check if the node already exists in our registry
        if self.nodes.read().await.contains_key(&node_uid) {
            println!("WE ALREADY HAD THIS NODE");
            return;
        }

        // Add the node to our registry and get the new size
        let size = {
            let mut nodes = self.nodes.write().await;
            println!(
                "{}{}",
                "ADDING NODE".white().on_red().bold().underline(),
                node_uid
            );
            nodes.insert(node_uid, node);
            let size = nodes.len();
            println!("Current node map: {:?}", nodes);
            size
        };

        // Update the cluster size in the shared state
        let mut state = self.state.write().await;
        state.cluster_size = size;
    }

    /// Removes a node from the cluster.
    ///
    /// This method removes a node from the cluster's node registry if it exists.
    /// After removal, it updates the shared state with the new cluster size.
    /// The method includes debug logging to track node removal operations.
    ///
    /// # Arguments
    ///
    /// * `node_uid` - Unique identifier of the node to remove, typically its address
    ///
    /// # Side Effects
    ///
    /// * Updates the internal nodes map by removing the specified node
    /// * Updates the cluster size in the shared state
    /// * Logs diagnostic information about the removal operation
    pub async fn remove_node(&self, node_uid: Arc<str>) {
        debug!(
            "{}{}",
            "CALING REMOVE NODE FUNCTION WITH PARAMS OF:"
                .white()
                .on_green()
                .bold(),
            node_uid.green()
        );

        // First check if the node exists in our registry
        {
            let nodes_read = self.nodes.read().await;
            if !nodes_read.contains_key(&node_uid) {
                log::info!("Attempted to remove a node that does not exist");
                log::info!("Current nodes: {:?}", nodes_read);
                return;
            }
        }

        // Remove the node from our registry
        let mut nodes = self.nodes.write().await;
        log::info!("Removing node: {}", node_uid.white().on_green().bold());
        nodes.remove(&node_uid);

        // Update the cluster size in the shared state
        let mut state = self.state.write().await;
        state.cluster_size = nodes.len();
    }

    /// Retrieves a list of all known nodes in the cluster.
    ///
    /// This method provides a snapshot of all the nodes currently registered
    /// in the cluster manager. It's useful for operations that need to iterate
    /// over all nodes or display cluster status information.
    ///
    /// # Returns
    ///
    /// A vector containing information about all known nodes in the cluster
    pub async fn get_nodes(&self) -> Vec<NodeInfo> {
        let nodes = self.nodes.read().await;
        nodes.values().cloned().collect()
    }

    /// Retrieves a list of all known nodes plus the current node.
    ///
    /// This method provides a complete view of the cluster including the current node.
    /// It's particularly useful for operations that need a complete picture of the cluster,
    /// such as leader election or quorum calculations.
    ///
    /// # Returns
    ///
    /// A vector containing information about all nodes in the cluster, including the current node
    ///
    /// # Side Effects
    ///
    /// * Prints diagnostic information about the current node and known nodes to console
    pub async fn get_nodes_and_self(&self) -> Vec<NodeInfo> {
        let state = self.state.read().await;
        let nodes = self.nodes.read().await;

        // Collect all known nodes into a vector
        let mut all_nodes: Vec<NodeInfo> = nodes.values().cloned().collect();

        // Add the current node to the collection
        all_nodes.push(NodeInfo {
            id: format!("{}", state.node_id).into(),
            address: state.node_id.split(':').next().unwrap_or_default().into(),
            port: state
                .node_id
                .split(':')
                .nth(1)
                .unwrap_or_default()
                .parse()
                .unwrap_or(0),
        });

        // Print diagnostic information
        println!("Current node ID: {}", state.node_id);
        println!("Known nodes: {:?}", nodes);

        all_nodes
    }

    /// Checks if a specific node is currently active in the cluster.
    ///
    /// This method determines if a node is still considered active within the cluster
    /// by checking if it exists in the nodes registry. It's useful for operations that
    /// need to verify a node's presence before attempting to communicate with it.
    ///
    /// # Arguments
    ///
    /// * `node_uid` - Unique identifier of the node to check, typically its address
    ///
    /// # Returns
    ///
    /// `true` if the node is active in the cluster, `false` otherwise
    pub async fn is_node_alive(&self, node_uid: Arc<str>) -> bool {
        let nodes = self.nodes.read().await;
        nodes.contains_key(&node_uid)
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/config/mod.rs:

use lazy_static::lazy_static;
use serde::{Deserialize, Serialize};
use std::sync::Arc;

/// Configuration for the OmniOrchestrator server application.
///
/// This structure defines all the configurable parameters for the server,
/// including network settings and behavior options. It supports serialization
/// to and deserialization from JSON for persistent configuration.
///
/// The configuration can be loaded from a file or generated with default
/// values if no configuration file exists.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ServerConfig {
    /// The port number on which the server will listen
    pub port: u16,

    /// The IP address to which the server will bind
    pub address: String,

    /// Whether to apply syntax highlighting to SQL logs
    pub highlight_sql: bool,

    /// List of other server instances in the cluster
    pub instances: Vec<Instance>,
}

/// Represents an instance of the server in the cluster.
///
/// This structure contains the network location information for a server
/// instance that is part of the OmniOrchestrator cluster. It's used for
/// peer discovery and communication between cluster nodes.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Instance {
    /// The port number on which the instance is listening
    pub port: u16,

    /// The hostname or IP address of the instance
    pub address: String,
}

/// Default implementation for ServerConfig.
///
/// Provides reasonable default values for a server configuration to be
/// used when no custom configuration is provided or when initializing
/// a new configuration file.
impl Default for ServerConfig {
    fn default() -> Self {
        Self {
            port: 8000,
            address: "127.0.0.1".to_string(),
            highlight_sql: true,
            instances: vec![Instance {
                port: 8000,
                address: "example.com".to_string(),
            }],
        }
    }
}

/// Possible errors that can occur during configuration operations.
///
/// This enum represents the various error conditions that might arise
/// when reading from or writing to the configuration file.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum ConfigError {
    /// Indicates that the configuration file could not be found
    FileNotFound,

    /// Indicates that writing to the configuration file failed
    FailedToWrite,

    /// Indicates that parsing the configuration file content failed
    ParseError,
}

/// Global static reference to the server configuration.
///
/// This lazy_static provides thread-safe access to the server configuration
/// throughout the application. It is initialized when first accessed,
/// reading from the configuration file or creating default settings if
/// no configuration exists.
///
/// # Panics
///
/// Panics if the configuration cannot be read or written, which would
/// prevent the server from starting properly.
lazy_static! {
    pub static ref SERVER_CONFIG: Arc<ServerConfig> =
        Arc::new(ServerConfig::read().expect("Failed to initalize server config"));
}

impl ServerConfig {
    /// Reads the server configuration from the config file.
    ///
    /// Attempts to load the configuration from "config.json" in the current
    /// directory. If the file doesn't exist or can't be read, it creates a new
    /// configuration file with default values and returns those defaults.
    ///
    /// # Returns
    ///
    /// * `Ok(ServerConfig)` - Successfully loaded or created configuration
    /// * `Err(ConfigError)` - Failed to parse existing configuration
    ///
    /// # Error Handling
    ///
    /// - If the file doesn't exist, creates a default configuration
    /// - If the file exists but can't be parsed, returns a ParseError
    pub fn read() -> Result<Self, ConfigError> {
        let config_path = "config.json";
        let config_content = match std::fs::read_to_string(config_path) {
            Ok(content) => content,
            Err(_) => {
                // If file doesn't exist, create a default configuration
                Self::write_default().expect("Failed to write default config");
                return Ok(ServerConfig::default());
            }
        };

        // Parse the configuration from JSON
        let config: ServerConfig = match serde_json::from_str(&config_content) {
            Ok(config) => config,
            Err(_) => return Err(ConfigError::ParseError),
        };

        Ok(config)
    }

    /// Writes the current configuration to the config file.
    ///
    /// Serializes the configuration to JSON and writes it to "config.json"
    /// in the current directory. This allows configuration changes to persist
    /// across server restarts.
    ///
    /// # Returns
    ///
    /// * `Ok(())` - Successfully wrote configuration to file
    /// * `Err(ConfigError)` - Failed to serialize or write configuration
    ///
    /// # Error Handling
    ///
    /// - Returns ParseError if serialization to JSON fails
    /// - Returns FailedToWrite if writing to the file fails
    pub fn write(&self) -> Result<(), ConfigError> {
        let config_path = "config.json";

        // Serialize the configuration to pretty-printed JSON
        let config_content = match serde_json::to_string_pretty(&self) {
            Ok(content) => content,
            Err(_) => return Err(ConfigError::ParseError),
        };

        // Write the JSON to the configuration file
        match std::fs::write(config_path, config_content) {
            Ok(_) => Ok(()),
            Err(_) => Err(ConfigError::FailedToWrite),
        }
    }

    /// Creates and writes a default configuration to the config file.
    ///
    /// This is a convenience method that creates a ServerConfig with default
    /// values and writes it to the configuration file. It's typically used
    /// when no configuration file exists yet.
    ///
    /// # Returns
    ///
    /// * `Ok(())` - Successfully wrote default configuration to file
    /// * `Err(ConfigError)` - Failed to write default configuration
    pub fn write_default() -> Result<(), ConfigError> {
        let config = ServerConfig::default();
        config.write()
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/mod.rs:

pub mod utils;
pub mod v1;

use sqlx::{Acquire, MySql};
use syntect::{
    easy::HighlightLines,
    highlighting::{Style, ThemeSet},
    parsing::SyntaxSet,
    util::{as_24_bit_terminal_escaped, LinesWithEndings},
};
use utils::split_sql_statements;
pub use v1::tables;

pub async fn init_schema(version: i64, pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> {
    println!("Initializing schema version {}", version);

    // Load base schema
    let mut statements = split_sql_statements(include_str!("../../sql/db_init.sql"));

    // Add all versions up to the requested schema version
    for v in 1..=version {
        let version_file = format!("./sql/versions/V{}/up.sql", v);
        if let Ok(sql) = std::fs::read_to_string(version_file.clone()) {
            println!("Stepping up to version {} using {}", v, version_file);
            statements.extend(split_sql_statements(&sql));
        }
    }

    // let ps = SyntaxSet::load_defaults_newlines();
    // let ts = ThemeSet::load_defaults();
    // let theme = &ts.themes["base16-ocean.dark"];
    // let new_theme = theme.clone();
    // new_theme.settings.background.unwrap().a = 1;
    // let syntax = ps.find_syntax_by_extension("sql").unwrap();
    // let mut h = HighlightLines::new(syntax, &new_theme);
    // let statements_str = statements.join("\n");
    // for line in LinesWithEndings::from(statements_str.as_str()) {
    //     let ranges: Vec<(Style, &str)> = h.highlight_line(line, &ps).unwrap();
    //     let escaped = as_24_bit_terminal_escaped(&ranges[..], true);
    //     print!("{}", escaped);
    // }

    // Execute each statement separately
    for statement in statements {
        if !statement.trim().is_empty() {
            println!("Executing statement: {}", statement);
            sqlx::query(&statement).execute(pool).await?;
        }
    }

    Ok(())
}

pub async fn sample_data(pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> {
    let mut conn = pool.acquire().await?;
    let trans = conn.begin().await?;
    let statements = split_sql_statements(include_str!("../../sql/sample_data.sql"));

    // Execute each statement separately
    for statement in statements {
        if !statement.trim().is_empty() {
            println!("Executing statement: {}", statement);
            sqlx::query(&statement).execute(pool).await?;
        }
    }

    Ok(())
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/utils.rs:

/// Split SQL into individual statements while handling edge cases
pub fn split_sql_statements(sql: &str) -> Vec<String> {
    let mut statements = Vec::new();
    let mut current_statement = String::new();
    let mut in_string = false;
    let mut in_comment = false;
    let mut delimiter = ';';

    for line in sql.lines() {
        let trimmed = line.trim();

        // Skip empty lines
        if trimmed.is_empty() {
            continue;
        }

        // Handle DELIMITER changes (common in MySQL scripts)
        if trimmed.to_uppercase().starts_with("DELIMITER") {
            if let Some(new_delimiter) = trimmed.chars().nth(9) {
                delimiter = new_delimiter;
                continue;
            }
        }

        // Handle comments
        if trimmed.starts_with("--") || trimmed.starts_with("#") {
            continue;
        }

        if trimmed.starts_with("/*") {
            in_comment = true;
            continue;
        }

        if trimmed.ends_with("*/") {
            in_comment = false;
            continue;
        }

        if in_comment {
            continue;
        }

        // Add the line to current statement
        current_statement.push_str(line);
        current_statement.push('\n');

        // Check for statement termination
        let mut chars: Vec<char> = line.chars().collect();
        while let Some(c) = chars.pop() {
            if c == '"' || c == '\'' {
                in_string = !in_string;
            } else if c == delimiter && !in_string {
                // We found a statement terminator
                if !current_statement.trim().is_empty() {
                    statements.push(current_statement.trim().to_string());
                    current_statement.clear();
                }
                break;
            }
        }
    }

    // Add the last statement if it doesn't end with a delimiter
    if !current_statement.trim().is_empty() {
        statements.push(current_statement.trim().to_string());
    }

    statements
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/mod.rs:

pub mod queries;
pub mod tables;
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/app.rs:

use super::super::tables::App;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Retrieves a paginated list of applications from the database.
///
/// This function fetches a subset of applications based on pagination parameters,
/// ordering them by their ID in ascending order. Pagination helps manage large
/// datasets by retrieving only a specific "page" of results.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `page` - Zero-based page number (e.g., 0 for first page, 1 for second page)
/// * `per_page` - Number of records to fetch per page
///
/// # Returns
///
/// * `Ok(Vec<App>)` - Successfully retrieved list of applications
/// * `Err(anyhow::Error)` - Failed to fetch applications, with context
///
/// # Examples
///
/// ```
/// let apps = list_apps(&pool, 0, 10).await?; // Get first 10 apps
/// ```
pub async fn list_apps(pool: &Pool<MySql>, page: i64, per_page: i64) -> anyhow::Result<Vec<App>> {
    println!("Attempting to fetch apps from database...");

    let result = sqlx::query_as::<_, App>("SELECT * FROM apps ORDER BY id ASC LIMIT ? OFFSET ?")
        .bind(per_page)
        .bind(page * per_page)
        .fetch_all(pool)
        .await;

    match result {
        Ok(apps) => {
            println!("Successfully fetched {} apps", apps.len());
            Ok(apps)
        }
        Err(e) => {
            eprintln!("Error fetching apps: {:#?}", e);
            Err(anyhow::Error::new(e).context("Failed to fetch apps"))
        }
    }
}

/// Retrieves a specific application by its unique identifier.
///
/// This function fetches a single application record matching the provided ID.
/// It's typically used for retrieving detailed information about a specific application.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the application to retrieve
///
/// # Returns
///
/// * `Ok(App)` - Successfully retrieved application
/// * `Err(anyhow::Error)` - Failed to fetch application (including if not found)
///
/// # Error Handling
///
/// Returns an error if no application with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_app_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<App> {
    let app = sqlx::query_as::<_, App>("SELECT * FROM apps WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch app")?;

    Ok(app)
}

/// Retrieves all applications belonging to a specific organization.
///
/// This function fetches all applications associated with the provided organization ID,
/// ordered by creation date in descending order (newest first). It's typically used
/// to display all applications owned by an organization.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `org_id` - Organization identifier to filter applications by
///
/// # Returns
///
/// * `Ok(Vec<App>)` - Successfully retrieved list of applications for the organization
/// * `Err(anyhow::Error)` - Failed to fetch applications
///
/// # Note
///
/// This function will return an empty vector if the organization exists but has no applications.
pub async fn get_apps_by_org(pool: &Pool<MySql>, org_id: i64) -> anyhow::Result<Vec<App>> {
    let apps =
        sqlx::query_as::<_, App>("SELECT * FROM apps WHERE org_id = ? ORDER BY created_at DESC")
            .bind(org_id)
            .fetch_all(pool)
            .await
            .context("Failed to fetch org apps")?;

    Ok(apps)
}

/// Creates a new application in the database.
///
/// This function inserts a new application record with the provided parameters.
/// It handles both required fields (name, organization ID) and optional fields.
/// The application is created with maintenance mode disabled by default.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `name` - Name of the application
/// * `org_id` - Organization ID that the application belongs to
/// * `git_repo` - Optional URL of the Git repository for the application
/// * `git_branch` - Optional branch name in the Git repository
/// * `container_image_url` - Optional URL for a container image
/// * `region_id` - Optional ID of the deployment region
///
/// # Returns
///
/// * `Ok(App)` - Successfully created application, including database-assigned fields
/// * `Err(anyhow::Error)` - Failed to create application
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn create_app(
    pool: &Pool<MySql>,
    name: &str,
    org_id: i64,
    git_repo: Option<&str>,
    git_branch: Option<&str>,
    container_image_url: Option<&str>,
    region_id: Option<i64>,
) -> anyhow::Result<App> {
    // Begin transaction
    let mut tx = pool.begin().await?;

    // Define query to insert app with default maintenance_mode set to false
    let app = sqlx::query_as::<_, App>(
        r#"INSERT INTO apps (
            name, org_id, git_repo, git_branch, container_image_url, region_id, maintenance_mode
        ) VALUES (?, ?, ?, ?, ?, ?, false)"#,
    )
    // Bind required parameters
    .bind(name)
    .bind(org_id)
    // Bind optional parameters
    .bind(git_repo)
    .bind(git_branch)
    .bind(container_image_url)
    .bind(region_id)
    // Execute query and handle errors
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create app")?;

    // Commit transaction
    tx.commit().await?;

    // Return newly created app
    Ok(app)
}

/// Updates an existing application in the database.
///
/// This function modifies an application record with the provided parameters.
/// It uses a dynamic SQL query that only updates fields for which values are provided,
/// leaving other fields unchanged. The updated_at timestamp is always updated
/// to reflect the modification time.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the application to update
/// * `name` - Optional new name for the application
/// * `git_repo` - Optional new Git repository URL
/// * `git_branch` - Optional new Git branch
/// * `container_image_url` - Optional new container image URL
/// * `region_id` - Optional new region ID
/// * `maintenance_mode` - Optional new maintenance mode status
///
/// # Returns
///
/// * `Ok(App)` - Successfully updated application with all current values
/// * `Err(anyhow::Error)` - Failed to update application
///
/// # Dynamic Query Building
///
/// The function dynamically constructs the UPDATE SQL statement based on which
/// parameters have values. This ensures the query only updates the fields that
/// need to change, improving efficiency and reducing the risk of unintended changes.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn update_app(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    git_repo: Option<&str>,
    git_branch: Option<&str>,
    container_image_url: Option<&str>,
    region_id: Option<i64>,
    maintenance_mode: Option<bool>,
) -> anyhow::Result<App> {
    // Define which fields are being updated
    let update_fields = [
        (name.is_some(), "name = ?"),
        (git_repo.is_some(), "git_repo = ?"),
        (git_branch.is_some(), "git_branch = ?"),
        (container_image_url.is_some(), "container_image_url = ?"),
        (region_id.is_some(), "region_id = ?"),
        (maintenance_mode.is_some(), "maintenance_mode = ?"),
    ];

    // Build update query with only the fields that have values
    let field_clauses = update_fields
        .iter()
        .filter(|(has_value, _)| *has_value)
        .map(|(_, field)| format!(", {}", field))
        .collect::<String>();

    let query = format!(
        "UPDATE apps SET updated_at = CURRENT_TIMESTAMP{} WHERE id = ?",
        field_clauses
    );

    // Start binding parameters
    let mut db_query = sqlx::query_as::<_, App>(&query);

    // Bind string parameters
    if let Some(val) = name {
        db_query = db_query.bind(val);
    }
    if let Some(val) = git_repo {
        db_query = db_query.bind(val);
    }
    if let Some(val) = git_branch {
        db_query = db_query.bind(val);
    }
    if let Some(val) = container_image_url {
        db_query = db_query.bind(val);
    }

    // Bind numeric/boolean parameters
    if let Some(val) = region_id {
        db_query = db_query.bind(val);
    }
    if let Some(val) = maintenance_mode {
        db_query = db_query.bind(val);
    }

    // Bind the ID parameter
    db_query = db_query.bind(id);

    // Execute the query in a transaction
    let mut tx = pool.begin().await?;
    let app = db_query
        .fetch_one(&mut *tx)
        .await
        .context("Failed to update app")?;

    tx.commit().await?;
    Ok(app)
}

/// Deletes an application from the database.
///
/// This function permanently removes an application record with the specified ID.
/// The operation is performed within a transaction to ensure data consistency.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the application to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the application
/// * `Err(anyhow::Error)` - Failed to delete the application
///
/// # Warning
///
/// This operation is irreversible. Once an application is deleted, all associated
/// data that depends on the application's existence may become invalid.
///
/// # Note
///
/// This function does not verify if the application exists before attempting deletion.
/// If the application does not exist, the operation will still succeed (as far as SQL is concerned),
/// but no rows will be affected.
pub async fn delete_app(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM apps WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete app")?;

    tx.commit().await?;
    Ok(())
}

/// Sets the maintenance mode status for an application.
///
/// This function updates only the maintenance_mode field of an application,
/// making it a more efficient alternative to update_app when only this field
/// needs to change. When an application is in maintenance mode, it typically
/// displays a maintenance page to users instead of normal operation.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the application to update
/// * `maintenance_mode` - Whether maintenance mode should be enabled (true) or disabled (false)
///
/// # Returns
///
/// * `Ok(App)` - Successfully updated application with the new maintenance mode status
/// * `Err(anyhow::Error)` - Failed to update maintenance mode
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn set_maintenance_mode(
    pool: &Pool<MySql>,
    id: i64,
    maintenance_mode: bool,
) -> anyhow::Result<App> {
    let mut tx = pool.begin().await?;

    let app = sqlx::query_as::<_, App>(
        "UPDATE apps SET maintenance_mode = ?, updated_at = CURRENT_TIMESTAMP WHERE id = ?",
    )
    .bind(maintenance_mode)
    .bind(id)
    .fetch_one(&mut *tx)
    .await
    .context(format!("Failed to update app {} maintenance mode", id))?;

    tx.commit().await?;
    Ok(app)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/audit_log.rs:

use super::super::tables::AuditLog;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Creates a new audit log entry in the system.
///
/// This function records an action performed within the system, tracking who
/// performed the action, what organization they belong to, what action was
/// performed, on what type of resource, and which specific resource was affected.
/// It serves as a critical component for maintaining accountability and tracking
/// system changes.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Optional ID of the user who performed the action (None for system actions)
/// * `org_id` - Optional ID of the organization in which the action occurred
/// * `action` - Description of the action performed (e.g., "create", "update", "delete")
/// * `resource_type` - Type of resource affected (e.g., "app", "deployment", "user")
/// * `resource_id` - Optional identifier of the specific resource affected
///
/// # Returns
///
/// * `Ok(AuditLog)` - Successfully created audit log entry with all database-assigned fields
/// * `Err(anyhow::Error)` - Failed to create the audit log entry
///
/// # Examples
///
/// ```
/// // Log a user creating an application
/// create_audit_log(
///     &pool,
///     Some(user_id),
///     Some(org_id),
///     "create",
///     "app",
///     Some(app_id.to_string())
/// ).await?;
///
/// // Log a system maintenance action
/// create_audit_log(
///     &pool,
///     None,
///     None,
///     "maintenance",
///     "system",
///     None
/// ).await?;
/// ```
pub async fn create_audit_log(
    pool: &Pool<MySql>,
    user_id: Option<i64>,
    org_id: Option<i64>,
    action: &str,
    resource_type: &str,
    resource_id: Option<String>,
) -> anyhow::Result<AuditLog> {
    let audit_log = sqlx::query_as::<_, AuditLog>(
        r#"
            INSERT INTO audit_logs (
            user_id, org_id, action, resource_type, resource_id
            ) VALUES (?, ?, ?, ?, ?)
        "#,
    )
    .bind(user_id)
    .bind(org_id)
    .bind(action)
    .bind(resource_type)
    .bind(resource_id)
    .fetch_one(pool)
    .await
    .context("Failed to create audit log")?;

    Ok(audit_log)
}

/// Retrieves a paginated list of audit logs ordered by creation time.
///
/// This function fetches audit logs with pagination support, allowing for
/// efficient browsing through potentially large numbers of log entries.
/// The most recent logs are returned first.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `limit` - Maximum number of logs to retrieve in this page
/// * `page` - Zero-based page offset (e.g., 0 for first page, 1 for second page)
///
/// # Returns
///
/// * `Ok(Vec<AuditLog>)` - Successfully retrieved audit logs for the requested page
/// * `Err(anyhow::Error)` - Failed to fetch the audit logs
///
/// # Pagination
///
/// The function calculates the appropriate OFFSET based on the page and limit values.
/// For example, with a limit of 10:
/// - page 0 → entries 0-9
/// - page 1 → entries 10-19
/// - page 2 → entries 20-29
///
/// # Notes
///
/// The page parameter in this function represents the page number, not the offset value.
/// The actual offset is calculated internally as `page * limit`.
pub async fn list_audit_logs_paginated(
    pool: &Pool<MySql>,
    limit: i64,
    page: i64,
) -> anyhow::Result<Vec<AuditLog>> {
    let audit_logs = sqlx::query_as::<_, AuditLog>(
        r#"
            SELECT * FROM audit_logs 
            ORDER BY created_at DESC 
            LIMIT ? OFFSET ?
        "#,
    )
    .bind(limit)
    .bind(page)
    .fetch_all(pool)
    .await
    .context("Failed to fetch audit logs")?;

    Ok(audit_logs)
}

/// Retrieves audit logs for a specific resource.
///
/// This function fetches audit logs related to a particular resource, identified
/// by its type and ID. This is useful for viewing the history of actions performed
/// on a specific entity in the system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `resource_type` - Type of resource to filter by (e.g., "app", "deployment")
/// * `resource_id` - Identifier of the specific resource to get logs for
/// * `limit` - Maximum number of logs to retrieve
///
/// # Returns
///
/// * `Ok(Vec<AuditLog>)` - Successfully retrieved audit logs for the resource
/// * `Err(anyhow::Error)` - Failed to fetch the resource audit logs
///
/// # Ordering
///
/// Results are ordered by creation time in descending order, so the most
/// recent actions appear first in the returned list.
///
/// # Example
///
/// ```
/// // Get the most recent 20 actions on an application
/// let app_history = get_audit_logs_by_resource(
///     &pool,
///     "app",
///     &app_id.to_string(),
///     20
/// ).await?;
/// ```
pub async fn get_audit_logs_by_resource(
    pool: &Pool<MySql>,
    resource_type: &str,
    resource_id: &str,
    limit: i64,
) -> anyhow::Result<Vec<AuditLog>> {
    let audit_logs = sqlx::query_as::<_, AuditLog>(
        r#"
            SELECT * FROM audit_logs 
            WHERE resource_type = ? AND resource_id = ?
            ORDER BY created_at DESC 
            LIMIT ?
        "#,
    )
    .bind(resource_type)
    .bind(resource_id)
    .bind(limit)
    .fetch_all(pool)
    .await
    .context("Failed to fetch resource audit logs")?;

    Ok(audit_logs)
}

/// Retrieves audit logs for actions performed by a specific user.
///
/// This function fetches audit logs for activities carried out by a particular user,
/// identified by their user ID. This is useful for monitoring user activities,
/// security auditing, or providing users with a history of their actions.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Unique identifier of the user whose logs to retrieve
/// * `limit` - Maximum number of logs to retrieve
///
/// # Returns
///
/// * `Ok(Vec<AuditLog>)` - Successfully retrieved audit logs for the user
/// * `Err(anyhow::Error)` - Failed to fetch the user audit logs
///
/// # Use Cases
///
/// Common use cases for this function include:
/// - Security monitoring for suspicious user activity
/// - User activity history displays in admin interfaces
/// - Accountability tracking for administrative actions
/// - Providing users with a history of their own actions in the system
///
/// # Ordering
///
/// Results are ordered by creation time in descending order, so the most
/// recent actions appear first in the returned list.
pub async fn get_user_audit_logs(
    pool: &Pool<MySql>,
    user_id: i64,
    limit: i64,
) -> anyhow::Result<Vec<AuditLog>> {
    let audit_logs = sqlx::query_as::<_, AuditLog>(
        r#"
            SELECT * FROM audit_logs 
            WHERE user_id = ?
            ORDER BY created_at DESC 
            LIMIT ?
        "#,
    )
    .bind(user_id)
    .bind(limit)
    .fetch_all(pool)
    .await
    .context("Failed to fetch user audit logs")?;

    Ok(audit_logs)
}

/// Retrieves audit logs for actions within a specific organization.
///
/// This function fetches audit logs for all activities that occurred within
/// a particular organization, identified by its organization ID. This is useful
/// for organizational-level auditing, compliance reporting, and activity monitoring.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `org_id` - Unique identifier of the organization whose logs to retrieve
/// * `limit` - Maximum number of logs to retrieve
///
/// # Returns
///
/// * `Ok(Vec<AuditLog>)` - Successfully retrieved audit logs for the organization
/// * `Err(anyhow::Error)` - Failed to fetch the organization audit logs
///
/// # Use Cases
///
/// Common use cases for this function include:
/// - Compliance reporting for organization activities
/// - Administrative oversight of organization-wide actions
/// - Organizational security auditing
/// - Activity dashboards for organization managers
///
/// # Ordering
///
/// Results are ordered by creation time in descending order, so the most
/// recent actions appear first in the returned list.
///
/// # Note
///
/// This function retrieves all actions associated with the organization,
/// regardless of which user performed them. This includes system actions
/// that affect the organization but weren't initiated by a specific user.
pub async fn get_org_audit_logs(
    pool: &Pool<MySql>,
    org_id: i64,
    limit: i64,
) -> anyhow::Result<Vec<AuditLog>> {
    let audit_logs = sqlx::query_as::<_, AuditLog>(
        r#"
            SELECT * FROM audit_logs 
            WHERE org_id = ?
            ORDER BY created_at DESC 
            LIMIT ?
        "#,
    )
    .bind(org_id)
    .bind(limit)
    .fetch_all(pool)
    .await
    .context("Failed to fetch organization audit logs")?;

    Ok(audit_logs)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/build.rs:

use super::super::tables::Build;
use anyhow::Context;
use sqlx::{FromRow, MySql, Pool};

/// Retrieves a paginated list of all builds in the system.
///
/// This function fetches builds with pagination support, ordering them by ID
/// in ascending order (oldest first). It provides a way to browse through
/// potentially large numbers of build records without loading them all at once.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `per_page` - Number of builds to return per page
/// * `page` - Zero-based page number (e.g., 0 for first page, 1 for second page)
///
/// # Returns
///
/// * `Ok(Vec<Build>)` - Successfully retrieved list of builds for the requested page
/// * `Err(anyhow::Error)` - Failed to fetch builds
///
/// # Pagination
///
/// The function calculates the appropriate OFFSET as `page * per_page`.
/// For example, with per_page = 10:
/// - page 0 → entries 0-9
/// - page 1 → entries 10-19
/// - page 2 → entries 20-29
pub async fn list_builds_paginated(
    pool: &Pool<MySql>,
    per_page: i64,
    page: i64,
) -> anyhow::Result<Vec<Build>> {
    let builds =
        sqlx::query_as::<_, Build>("SELECT * FROM builds ORDER BY id ASC LIMIT ? OFFSET ?")
            .bind(per_page)
            .bind(page)
            .fetch_all(pool)
            .await
            .context("Failed to fetch builds")?;

    Ok(builds)
}

/// Retrieves a paginated list of builds for a specific application.
///
/// This function fetches builds associated with a particular application,
/// with pagination support. Results are ordered by build ID in ascending order
/// (oldest first). This is useful for viewing the build history of a specific app.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose builds to retrieve
/// * `per_page` - Number of builds to return per page
/// * `offset` - Number of builds to skip (for pagination)
///
/// # Returns
///
/// * `Ok(Vec<Build>)` - Successfully retrieved list of builds for the application
/// * `Err(anyhow::Error)` - Failed to fetch builds
///
/// # Note
///
/// Unlike `list_builds_paginated`, this function uses a direct offset value
/// rather than calculating it from a page number. The caller must calculate
/// the appropriate offset based on their pagination scheme (typically `page * per_page`).
pub async fn list_builds_for_app_paginated(
    pool: &Pool<MySql>,
    app_id: i64,
    per_page: i64,
    offset: i64,
) -> anyhow::Result<Vec<Build>> {
    let builds = sqlx::query_as::<_, Build>(
        "SELECT * FROM builds WHERE app_id = ? ORDER BY id ASC LIMIT ? OFFSET ?",
    )
    .bind(app_id)
    .bind(per_page)
    .bind(offset)
    .fetch_all(pool)
    .await
    .context("Failed to fetch builds")?;

    Ok(builds)
}

/// Retrieves a specific build by its unique identifier.
///
/// This function fetches detailed information about a single build record.
/// It's typically used when specific build details are needed, such as
/// viewing build logs or checking build status.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to retrieve
///
/// # Returns
///
/// * `Ok(Build)` - Successfully retrieved build information
/// * `Err(anyhow::Error)` - Failed to fetch build (including if not found)
///
/// # Error Handling
///
/// Returns an error if no build with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_build_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Build> {
    let build = sqlx::query_as::<_, Build>("SELECT * FROM builds WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch build")?;

    Ok(build)
}

/// Creates a new build record in the database.
///
/// This function inserts a new build entry with the provided parameters.
/// It's typically called when a new build process is initiated for an application.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Identifier of the application this build belongs to
/// * `git_commit` - Git commit hash or identifier for this build
/// * `git_branch` - Git branch name used for this build
/// * `git_repo` - Git repository URL or identifier
/// * `status` - Initial status of the build (e.g., "pending", "in_progress")
/// * `build_log` - Initial build log content (may be empty or contain setup information)
///
/// # Returns
///
/// * `Ok(Vec<Build>)` - Successfully created build record(s)
/// * `Err(anyhow::Error)` - Failed to create build record
///
/// # Note
///
/// The function returns a vector of builds, which is unusual for a creation operation
/// that typically returns a single record. This may be due to specific implementation
/// requirements or to accommodate batch creation scenarios.
///
/// # Important
///
/// This function doesn't take a transaction parameter, so it commits changes
/// immediately. For operations that need to be part of a larger transaction,
/// consider enhancing this function to accept a transaction parameter.
pub async fn create_build(
    pool: &Pool<MySql>,
    app_id: i64,
    git_commit: &str,
    git_branch: &str,
    git_repo: &str,
    status: &str,
    build_log: &str,
) -> anyhow::Result<Vec<Build>> {
    let builds = sqlx::query_as::<_, Build>(
        "INSERT INTO builds (app_id, git_commit, git_branch, git_repo, status, build_log) VALUES (?, ?, ?, ?, ?, ?)"
    )
    .bind(app_id)
    .bind(git_commit)
    .bind(git_branch)
    .bind(git_repo)
    .bind(status)
    .bind(build_log)
    .fetch_all(pool)
    .await
    .context("Failed to update build")?;

    Ok(builds)
}

/// Updates an existing build record with new status and log information.
///
/// This function modifies a build record to reflect the current state of the
/// build process. It's typically called during or after a build process to
/// update its status and append to the build log.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to update
/// * `status` - New status of the build (e.g., "success", "failed", "in_progress")
/// * `build_log` - Updated build log content
///
/// # Returns
///
/// * `Ok(Build)` - Successfully updated build record
/// * `Err(anyhow::Error)` - Failed to update build
///
/// # Use Cases
///
/// Common use cases for this function include:
/// - Updating build status as it progresses through different stages
/// - Appending build output to the log as it becomes available
/// - Marking a build as complete with its final status
///
/// # Note
///
/// This function replaces the entire build log content rather than appending to it.
/// If incremental updates are needed, the caller should fetch the current log,
/// append to it, and then pass the complete updated log to this function.
pub async fn update_build(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    build_log: &str,
) -> anyhow::Result<Build> {
    let build =
        sqlx::query_as::<_, Build>("UPDATE builds SET status = ?, build_log = ? WHERE id = ?")
            .bind(status)
            .bind(build_log)
            .bind(id)
            .fetch_one(pool)
            .await
            .context("Failed to update build")?;

    Ok(build)
}

/// Deletes a specific build record from the database.
///
/// This function permanently removes a build record identified by its ID.
/// It's typically used for cleanup operations or when a build was created erroneously.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the build
/// * `Err(anyhow::Error)` - Failed to delete the build
///
/// # Warning
///
/// This operation is irreversible. Once a build is deleted, all associated
/// information including build logs and status history is permanently lost.
///
/// # Note
///
/// This function does not verify if the build exists before attempting deletion.
/// If the build does not exist, the operation will still succeed (as far as SQL is concerned),
/// but no rows will be affected.
pub async fn delete_build(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    sqlx::query("DELETE FROM builds WHERE id = ?")
        .bind(id)
        .execute(pool)
        .await
        .context("Failed to delete build")?;

    Ok(())
}

/// Deletes all build records associated with a specific application.
///
/// This function permanently removes all build records for a given application.
/// It's typically used when an application is being deleted, or when a complete
/// build history reset is desired.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose builds should be deleted
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the builds for the application
/// * `Err(anyhow::Error)` - Failed to delete the builds
///
/// # Warning
///
/// This operation is irreversible and bulk in nature. It will delete all build
/// records for the specified application without any additional confirmation.
/// Use with caution, especially in production environments.
///
/// # Use Cases
///
/// Common scenarios for using this function include:
/// - Application deletion (cleanup of associated data)
/// - Build history purging for storage optimization
/// - Resetting an application's build history before migration or major changes
///
/// # Note
///
/// If the application has no builds, this operation will succeed but affect zero rows.
pub async fn delete_builds_for_app(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<()> {
    sqlx::query("DELETE FROM builds WHERE app_id = ?")
        .bind(app_id)
        .execute(pool)
        .await
        .context("Failed to delete builds for app")?;

    Ok(())
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/deployment.rs:

use super::super::tables::{Build, Deployment};
use anyhow::Context;
use chrono::{DateTime, Utc};
use sqlx::{FromRow, MySql, Pool};

//=============================================================================
// Build Operations
//=============================================================================

/// Retrieves all builds for a specific application, ordered by creation time.
///
/// This function fetches the complete build history for an application, with
/// the most recent builds first. It's useful for displaying the build timeline
/// and history of an application.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose builds to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Build>)` - Successfully retrieved list of builds for the application
/// * `Err(anyhow::Error)` - Failed to fetch builds
///
/// # Note
///
/// This function returns all builds without pagination. For applications with
/// a large number of builds, consider using `get_app_builds` which supports
/// pagination.
pub async fn list_builds(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Build>> {
    let builds = sqlx::query_as::<_, Build>(
        "SELECT * FROM builds WHERE app_id = ? ORDER BY created_at DESC",
    )
    .bind(app_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch builds")?;

    Ok(builds)
}

/// Retrieves a specific build by its unique identifier.
///
/// This function fetches detailed information about a single build record.
/// It's typically used when detailed build information is needed, such as
/// for displaying build details or for triggering a deployment based on a build.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to retrieve
///
/// # Returns
///
/// * `Ok(Build)` - Successfully retrieved build information
/// * `Err(anyhow::Error)` - Failed to fetch build (including if not found)
///
/// # Error Handling
///
/// Returns an error if no build with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_build_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Build> {
    let build = sqlx::query_as::<_, Build>("SELECT * FROM builds WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch build")?;

    Ok(build)
}

/// Creates a new build record for an application.
///
/// This function initiates a build process by creating a build record in the database.
/// The build starts in a 'pending' status and can be updated as the build process progresses.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Identifier of the application this build belongs to
/// * `source_version` - Optional source version identifier (e.g., git commit hash or tag)
///
/// # Returns
///
/// * `Ok(Build)` - Successfully created build record
/// * `Err(anyhow::Error)` - Failed to create build record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn create_build(
    pool: &Pool<MySql>,
    app_id: i64,
    source_version: Option<&str>,
) -> anyhow::Result<Build> {
    let mut tx = pool.begin().await?;

    let build = sqlx::query_as::<_, Build>(
        "INSERT INTO builds (app_id, source_version, status) VALUES (?, ?, 'pending')",
    )
    .bind(app_id)
    .bind(source_version)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create build")?;

    tx.commit().await?;
    Ok(build)
}

/// Updates the status and timing information of an existing build.
///
/// This function modifies a build record to reflect its current state and progress.
/// It's typically called during the build lifecycle to update status from 'pending'
/// to 'in_progress' to 'succeeded' or 'failed', along with appropriate timestamps.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to update
/// * `status` - New status of the build (e.g., 'pending', 'in_progress', 'succeeded', 'failed')
/// * `started_at` - Optional timestamp when the build process started
/// * `completed_at` - Optional timestamp when the build process completed
///
/// # Returns
///
/// * `Ok(Build)` - Successfully updated build record
/// * `Err(anyhow::Error)` - Failed to update build
///
/// # Status Lifecycle
///
/// A typical build status lifecycle might be:
/// 1. 'pending' - Build is queued but not yet started
/// 2. 'in_progress' - Build process has begun (set started_at)
/// 3. 'succeeded' or 'failed' - Build has completed (set completed_at)
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn update_build_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    started_at: Option<DateTime<Utc>>,
    completed_at: Option<DateTime<Utc>>,
) -> anyhow::Result<Build> {
    let mut tx = pool.begin().await?;

    let build = sqlx::query_as::<_, Build>(
        r#"UPDATE builds 
        SET status = ?, started_at = ?, completed_at = ?
        WHERE id = ?"#,
    )
    .bind(status)
    .bind(started_at)
    .bind(completed_at)
    .bind(id)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to update build status")?;

    tx.commit().await?;
    Ok(build)
}

/// Retrieves the most recent successful build for an application.
///
/// This function finds the latest build with a 'succeeded' status for a given application.
/// It's commonly used for initiating deployments or for reporting the latest successful build.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application
///
/// # Returns
///
/// * `Ok(Build)` - Successfully retrieved the latest successful build
/// * `Err(anyhow::Error)` - Failed to fetch build or no successful build exists
///
/// # Error Handling
///
/// Returns an error if no successful builds exist for the application or
/// if a database error occurs during the query execution.
///
/// # Use Cases
///
/// Common use cases include:
/// - Determining what to deploy when a user requests "deploy latest build"
/// - Showing the latest valid build in the application dashboard
/// - Computing time since last successful build for metrics
pub async fn get_latest_successful_build(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Build> {
    let build = sqlx::query_as::<_, Build>(
        r#"SELECT * FROM builds 
        WHERE app_id = ? AND status = 'succeeded'
        ORDER BY created_at DESC LIMIT 1"#,
    )
    .bind(app_id)
    .fetch_one(pool)
    .await
    .context("Failed to fetch latest successful build")?;

    Ok(build)
}

/// Deletes a specific build from the database.
///
/// This function permanently removes a build record and should be used with caution.
/// It's typically used for cleanup operations or removing invalid builds.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the build
/// * `Err(anyhow::Error)` - Failed to delete the build
///
/// # Warning
///
/// This operation is irreversible. Consider the implications before deleting builds,
/// especially if they're referenced by deployments or other records.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_build(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM builds WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete build")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves a paginated list of builds for a specific application.
///
/// This function fetches builds associated with a particular application,
/// with pagination support. Results are ordered by creation time in descending order
/// (newest first).
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose builds to retrieve
/// * `limit` - Maximum number of builds to return
/// * `offset` - Number of builds to skip (for pagination)
///
/// # Returns
///
/// * `Ok(Vec<Build>)` - Successfully retrieved paginated list of builds
/// * `Err(anyhow::Error)` - Failed to fetch builds
///
/// # Pagination
///
/// The offset-based pagination works as follows:
/// - First page: offset=0, limit=N
/// - Second page: offset=N, limit=N
/// - Third page: offset=2*N, limit=N
///
/// # Use Cases
///
/// This function is preferred over `list_builds` when dealing with applications
/// that have a large number of builds, as it allows for efficient pagination.
pub async fn get_app_builds(
    pool: &Pool<MySql>,
    app_id: i64,
    limit: i64,
    offset: i64,
) -> anyhow::Result<Vec<Build>> {
    let builds = sqlx::query_as::<_, Build>(
        r#"SELECT * FROM builds 
        WHERE app_id = ?
        ORDER BY created_at DESC
        LIMIT ? OFFSET ?"#,
    )
    .bind(app_id)
    .bind(limit)
    .bind(offset)
    .fetch_all(pool)
    .await
    .context("Failed to fetch app builds")?;

    Ok(builds)
}

//=============================================================================
// Deployment Operations
//=============================================================================

/// Retrieves all deployments for a specific application, ordered by creation time.
///
/// This function fetches the complete deployment history for an application,
/// with the most recent deployments first. It's useful for displaying the
/// deployment timeline and history of an application.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose deployments to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Deployment>)` - Successfully retrieved list of deployments
/// * `Err(anyhow::Error)` - Failed to fetch deployments
///
/// # Note
///
/// This function returns all deployments without pagination. For applications with
/// a large number of deployments, consider using `get_app_deployments` which
/// supports pagination.
pub async fn list_deployments(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Deployment>> {
    let deployments = sqlx::query_as::<_, Deployment>(
        "SELECT * FROM deployments WHERE app_id = ? ORDER BY created_at DESC",
    )
    .bind(app_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch deployments")?;

    Ok(deployments)
}

/// Retrieves a specific deployment by its unique identifier.
///
/// This function fetches detailed information about a single deployment record.
/// It's typically used when detailed deployment information is needed, such as
/// for displaying deployment details or checking deployment status.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the deployment to retrieve
///
/// # Returns
///
/// * `Ok(Deployment)` - Successfully retrieved deployment information
/// * `Err(anyhow::Error)` - Failed to fetch deployment (including if not found)
///
/// # Error Handling
///
/// Returns an error if no deployment with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_deployment_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Deployment> {
    let deployment = sqlx::query_as::<_, Deployment>("SELECT * FROM deployments WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch deployment")?;

    Ok(deployment)
}

/// Creates a new deployment record for an application based on a specific build.
///
/// This function initiates a deployment process by creating a deployment record
/// in the database. The deployment starts in a 'pending' status and can be
/// updated as the deployment process progresses.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Identifier of the application this deployment belongs to
/// * `build_id` - Identifier of the build to deploy
///
/// # Returns
///
/// * `Ok(Deployment)` - Successfully created deployment record
/// * `Err(anyhow::Error)` - Failed to create deployment record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Relationships
///
/// Each deployment is associated with:
/// - An application (app_id)
/// - A specific build (build_id) that is being deployed
///
/// This allows tracking which version of the application is deployed and when.
pub async fn create_deployment(
    pool: &Pool<MySql>,
    app_id: i64,
    build_id: i64,
) -> anyhow::Result<Deployment> {
    let mut tx = pool.begin().await?;

    let deployment = sqlx::query_as::<_, Deployment>(
        "INSERT INTO deployments (app_id, build_id, status) VALUES (?, ?, 'pending')",
    )
    .bind(app_id)
    .bind(build_id)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create deployment")?;

    tx.commit().await?;
    Ok(deployment)
}

/// Updates the status and timing information of an existing deployment.
///
/// This function modifies a deployment record to reflect its current state and progress.
/// It's typically called during the deployment lifecycle to update status from 'pending'
/// to 'in_progress' to 'deployed' or 'failed', along with appropriate timestamps.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the deployment to update
/// * `status` - New status of the deployment (e.g., 'pending', 'in_progress', 'deployed', 'failed')
/// * `started_at` - Optional timestamp when the deployment process started
/// * `completed_at` - Optional timestamp when the deployment process completed
///
/// # Returns
///
/// * `Ok(Deployment)` - Successfully updated deployment record
/// * `Err(anyhow::Error)` - Failed to update deployment
///
/// # Status Lifecycle
///
/// A typical deployment status lifecycle might be:
/// 1. 'pending' - Deployment is queued but not yet started
/// 2. 'in_progress' - Deployment process has begun (set started_at)
/// 3. 'deployed' or 'failed' - Deployment has completed (set completed_at)
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn update_deployment_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    started_at: Option<DateTime<Utc>>,
    completed_at: Option<DateTime<Utc>>,
) -> anyhow::Result<Deployment> {
    let mut tx = pool.begin().await?;

    let deployment = sqlx::query_as::<_, Deployment>(
        r#"UPDATE deployments 
        SET status = ?, started_at = ?, completed_at = ?
        WHERE id = ?"#,
    )
    .bind(status)
    .bind(started_at)
    .bind(completed_at)
    .bind(id)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to update deployment status")?;

    tx.commit().await?;
    Ok(deployment)
}

/// Retrieves the most recent deployment for an application.
///
/// This function finds the latest deployment for a given application, regardless
/// of its status. It's commonly used for checking the current deployment status
/// or for display in application dashboards.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application
///
/// # Returns
///
/// * `Ok(Deployment)` - Successfully retrieved the latest deployment
/// * `Err(anyhow::Error)` - Failed to fetch deployment or no deployments exist
///
/// # Error Handling
///
/// Returns an error if no deployments exist for the application or
/// if a database error occurs during the query execution.
///
/// # Use Cases
///
/// Common use cases include:
/// - Showing the current deployment status in application dashboards
/// - Determining if a deployment is in progress
/// - Computing time since last deployment for metrics
pub async fn get_latest_deployment(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Deployment> {
    let deployment = sqlx::query_as::<_, Deployment>(
        r#"SELECT * FROM deployments 
        WHERE app_id = ? 
        ORDER BY created_at DESC 
        LIMIT 1"#,
    )
    .bind(app_id)
    .fetch_one(pool)
    .await
    .context("Failed to fetch latest deployment")?;

    Ok(deployment)
}

/// Retrieves successful deployments for a specific application.
///
/// This function fetches deployments with 'deployed' status for a given application,
/// limited to a specified number and ordered by creation time (newest first).
/// It's useful for displaying deployment history or for rollback operations.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application
/// * `limit` - Maximum number of successful deployments to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Deployment>)` - Successfully retrieved list of deployments
/// * `Err(anyhow::Error)` - Failed to fetch deployments
///
/// # Use Cases
///
/// Common use cases include:
/// - Providing a list of deployments that can be rolled back to
/// - Showing deployment history in application dashboards
/// - Tracking successful deployment frequency for metrics
pub async fn get_successful_deployments(
    pool: &Pool<MySql>,
    app_id: i64,
    limit: i64,
) -> anyhow::Result<Vec<Deployment>> {
    let deployments = sqlx::query_as::<_, Deployment>(
        r#"SELECT * FROM deployments 
        WHERE app_id = ? AND status = 'deployed'
        ORDER BY created_at DESC 
        LIMIT ?"#,
    )
    .bind(app_id)
    .bind(limit)
    .fetch_all(pool)
    .await
    .context("Failed to fetch successful deployments")?;

    Ok(deployments)
}

/// Deletes a specific deployment from the database.
///
/// This function permanently removes a deployment record and should be used with caution.
/// It's typically used for cleanup operations or removing invalid deployments.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the deployment to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the deployment
/// * `Err(anyhow::Error)` - Failed to delete the deployment
///
/// # Warning
///
/// This operation is irreversible. Consider the implications before deleting deployments,
/// especially for applications in production environments.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_deployment(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM deployments WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete deployment")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves a paginated list of deployments for a specific application.
///
/// This function fetches deployments associated with a particular application,
/// with pagination support. Results are ordered by creation time in descending order
/// (newest first).
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose deployments to retrieve
/// * `limit` - Maximum number of deployments to return
/// * `offset` - Number of deployments to skip (for pagination)
///
/// # Returns
///
/// * `Ok(Vec<Deployment>)` - Successfully retrieved paginated list of deployments
/// * `Err(anyhow::Error)` - Failed to fetch deployments
///
/// # Pagination
///
/// The offset-based pagination works as follows:
/// - First page: offset=0, limit=N
/// - Second page: offset=N, limit=N
/// - Third page: offset=2*N, limit=N
///
/// # Use Cases
///
/// This function is preferred over `list_deployments` when dealing with applications
/// that have a large number of deployments, as it allows for efficient pagination.
pub async fn get_app_deployments(
    pool: &Pool<MySql>,
    app_id: i64,
    limit: i64,
    offset: i64,
) -> anyhow::Result<Vec<Deployment>> {
    let deployments = sqlx::query_as::<_, Deployment>(
        r#"SELECT * FROM deployments 
        WHERE app_id = ?
        ORDER BY created_at DESC
        LIMIT ? OFFSET ?"#,
    )
    .bind(app_id)
    .bind(limit)
    .bind(offset)
    .fetch_all(pool)
    .await
    .context("Failed to fetch app deployments")?;

    Ok(deployments)
}

/// Retrieves a deployment with its associated build information.
///
/// This function fetches a deployment record together with the build it's
/// associated with, combining the data in a single query. This is more efficient
/// than making separate queries for deployment and build information.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `deployment_id` - Unique identifier of the deployment to retrieve
///
/// # Returns
///
/// * `Ok((Deployment, Build))` - Successfully retrieved deployment and build information
/// * `Err(anyhow::Error)` - Failed to fetch data (including if not found)
///
/// # Use Cases
///
/// Common use cases include:
/// - Displaying detailed deployment information including the build being deployed
/// - Getting complete information for logs or auditing
/// - Providing comprehensive information for deployment status pages
///
/// # Note
///
/// This function performs a JOIN operation to fetch both deployment and build data
/// in a single query, which is more efficient than making two separate database calls.
pub async fn get_deployment_with_build(
    pool: &Pool<MySql>,
    deployment_id: i64,
) -> anyhow::Result<(Deployment, Build)> {
    let row = sqlx::query(
        r#"SELECT d.*, b.* FROM deployments d
        JOIN builds b ON d.build_id = b.id
        WHERE d.id = ?"#,
    )
    .bind(deployment_id)
    .fetch_one(pool)
    .await
    .context("Failed to fetch deployment with build")?;

    let deployment = Deployment::from_row(&row)?;
    let build = Build::from_row(&row)?;

    Ok((deployment, build))
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/instance.rs:

use super::super::tables::Instance;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Retrieves all instances for a specific application.
///
/// This function fetches all instances associated with an application, ordered by
/// creation time with the most recent first. It provides a complete view of all
/// compute resources allocated to an application.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose instances to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Instance>)` - Successfully retrieved list of instances
/// * `Err(anyhow::Error)` - Failed to fetch instances
///
/// # Use Cases
///
/// Common use cases include:
/// - Displaying all instances in an application dashboard
/// - Monitoring resource usage across an application
/// - Auditing instance allocation and lifecycle
pub async fn list_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Instance>> {
    let instances = sqlx::query_as::<_, Instance>(
        "SELECT * FROM instances WHERE app_id = ? ORDER BY created_at DESC",
    )
    .bind(app_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch instances")?;

    Ok(instances)
}

/// Retrieves a specific instance by its unique identifier.
///
/// This function fetches detailed information about a single compute instance.
/// It's typically used when specific instance details are needed, such as
/// for status monitoring or management operations.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the instance to retrieve
///
/// # Returns
///
/// * `Ok(Instance)` - Successfully retrieved instance information
/// * `Err(anyhow::Error)` - Failed to fetch instance (including if not found)
///
/// # Error Handling
///
/// Returns an error if no instance with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_instance_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Instance> {
    let instance = sqlx::query_as::<_, Instance>("SELECT * FROM instances WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch instance")?;

    Ok(instance)
}

/// Creates a new compute instance for an application.
///
/// This function provisions a new compute instance for an application with the
/// specified instance type. The instance is initially created with a 'provisioning'
/// status and 'running' instance_status.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Identifier of the application this instance belongs to
/// * `instance_type` - Type of instance to create (e.g., 'small', 'medium', 'large')
///
/// # Returns
///
/// * `Ok(Instance)` - Successfully created instance record
/// * `Err(anyhow::Error)` - Failed to create instance record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # State Model
///
/// The instance is created with:
/// - `status`: 'provisioning' - Indicates the instance is being set up
/// - `instance_status`: 'running' - Indicates the intended operational state
///
/// These states will be updated as the instance progresses through its lifecycle.
pub async fn create_instance(
    pool: &Pool<MySql>,
    app_id: i64,
    instance_type: &str,
) -> anyhow::Result<Instance> {
    let mut tx = pool.begin().await?;

    let instance = sqlx::query_as::<_, Instance>(
        r#"INSERT INTO instances (
            app_id, instance_type, status, instance_status
        ) VALUES (?, ?, 'provisioning', 'running')"#,
    )
    .bind(app_id)
    .bind(instance_type)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create instance")?;

    tx.commit().await?;
    Ok(instance)
}

/// Updates the status and details of an existing instance.
///
/// This function modifies an instance record to reflect its current state and
/// associated runtime information. It's typically called during the instance
/// lifecycle as it changes state or is assigned to specific infrastructure.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the instance to update
/// * `status` - New provisioning status (e.g., 'provisioning', 'running', 'failed')
/// * `instance_status` - New operational status (e.g., 'running', 'stopped', 'terminated')
/// * `container_id` - Optional identifier of the container running the instance
/// * `node_name` - Optional name of the node hosting the instance
///
/// # Returns
///
/// * `Ok(Instance)` - Successfully updated instance record
/// * `Err(anyhow::Error)` - Failed to update instance
///
/// # Status Model
///
/// The instance has two status fields:
/// - `status`: Represents the provisioning lifecycle (provisioning, running, failed)
/// - `instance_status`: Represents the operational state (running, stopped, terminated)
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn update_instance_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    instance_status: &str,
    container_id: Option<&str>,
    node_name: Option<&str>,
) -> anyhow::Result<Instance> {
    let mut tx = pool.begin().await?;

    let instance = sqlx::query_as::<_, Instance>(
        r#"UPDATE instances 
        SET status = ?, instance_status = ?, container_id = ?, node_name = ?, 
            updated_at = CURRENT_TIMESTAMP 
        WHERE id = ?"#,
    )
    .bind(status)
    .bind(instance_status)
    .bind(container_id)
    .bind(node_name)
    .bind(id)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to update instance status")?;

    tx.commit().await?;
    Ok(instance)
}

/// Deletes a specific instance from the database.
///
/// This function permanently removes an instance record from the database.
/// It's typically used for cleanup operations after an instance has been
/// terminated, or to remove invalid instances.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the instance to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the instance
/// * `Err(anyhow::Error)` - Failed to delete the instance
///
/// # Warning
///
/// This operation is irreversible and should generally only be performed after
/// ensuring that the actual compute resource has been properly terminated.
/// Otherwise, resource leaks may occur.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_instance(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM instances WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete instance")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves all running instances for a specific application.
///
/// This function fetches all instances in the 'running' state for an application,
/// ordered by creation time with the most recent first. It's useful for monitoring
/// active compute resources and managing application scaling.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose running instances to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Instance>)` - Successfully retrieved list of running instances
/// * `Err(anyhow::Error)` - Failed to fetch running instances
///
/// # Use Cases
///
/// Common use cases include:
/// - Monitoring active compute resources
/// - Load balancing traffic across running instances
/// - Determining if auto-scaling is necessary
/// - Checking application health through instance distribution
pub async fn get_running_instances(
    pool: &Pool<MySql>,
    app_id: i64,
) -> anyhow::Result<Vec<Instance>> {
    let instances = sqlx::query_as::<_, Instance>(
        r#"SELECT * FROM instances 
        WHERE app_id = ? AND instance_status = 'running'
        ORDER BY created_at DESC"#,
    )
    .bind(app_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch running instances")?;

    Ok(instances)
}

/// Counts the number of running instances for a specific application.
///
/// This function returns the total count of instances in the 'running' state
/// for an application. It's more efficient than fetching all instances and
/// counting them, especially when only the count is needed.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application
///
/// # Returns
///
/// * `Ok(i64)` - Successfully retrieved count of running instances
/// * `Err(anyhow::Error)` - Failed to count running instances
///
/// # Use Cases
///
/// Common use cases include:
/// - Auto-scaling decisions based on current instance count
/// - Monitoring application capacity
/// - Enforcing instance limits based on account tier
/// - Billing calculations based on active instance time
pub async fn count_running_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<i64> {
    let count = sqlx::query_scalar::<_, i64>(
        r#"SELECT COUNT(*) FROM instances 
        WHERE app_id = ? AND instance_status = 'running'"#,
    )
    .bind(app_id)
    .fetch_one(pool)
    .await
    .context("Failed to count running instances")?;

    Ok(count)
}

/// Terminates all running instances for a specific application.
///
/// This function marks all running instances of an application as 'terminated'.
/// It's typically used during application shutdown, maintenance, or redeployment
/// scenarios when all compute resources need to be released.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose instances to terminate
///
/// # Returns
///
/// * `Ok(())` - Successfully marked instances as terminated
/// * `Err(anyhow::Error)` - Failed to terminate instances
///
/// # Important
///
/// This function only updates the database records to reflect termination.
/// The actual termination of compute resources should be handled by a separate
/// process that reacts to these status changes.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Use Cases
///
/// Common scenarios for using this function include:
/// - Application shutdown or decommissioning
/// - Emergency resource release during cost overruns
/// - Preparing for maintenance or major version upgrades
/// - Responding to security incidents requiring isolation
pub async fn terminate_all_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query(
        r#"UPDATE instances 
        SET status = 'terminated', 
            instance_status = 'terminated',
            updated_at = CURRENT_TIMESTAMP 
        WHERE app_id = ? AND instance_status = 'running'"#,
    )
    .bind(app_id)
    .execute(&mut *tx)
    .await
    .context("Failed to terminate instances")?;

    tx.commit().await?;
    Ok(())
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/metadata.rs:

use anyhow::{Context, Result};
use lazy_static::lazy_static;
use sqlx::{MySql, Pool};
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::Mutex;

/// Global mutex for synchronizing metadata operations.
///
/// This mutex prevents race conditions when multiple threads attempt to modify
/// the metadata table simultaneously. It's particularly important for operations
/// like table creation and key deduplication which require exclusive access.
lazy_static! {
    static ref METADATA_MUTEX: Mutex<()> = Mutex::new(());
}

/// Creates the metadata table in the database if it doesn't already exist.
///
/// This function ensures that the system has a place to store key-value metadata.
/// It uses a mutex to prevent multiple threads from attempting to create the table
/// simultaneously, and includes schema optimizations like indices and uniqueness constraints.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(())` - Table was successfully created or already existed
/// * `Err(anyhow::Error)` - Failed to create the table
///
/// # Concurrency
///
/// This function acquires the global metadata mutex to ensure thread safety.
/// If the table already exists, it returns immediately without performing any changes.
///
/// # Schema
///
/// The metadata table is created with the following schema:
/// - `id`: Auto-incrementing primary key
/// - `key`: Unique string identifier (indexed for fast lookups)
/// - `value`: Text field storing the metadata value
/// - `created_at`: Timestamp of when the record was created
/// - `updated_at`: Timestamp of the last update to the record
pub async fn create_meta_table(pool: &Pool<MySql>) -> Result<()> {
    // Acquire a lock to ensure only one thread can modify the metadata table at a time
    let _lock = METADATA_MUTEX.lock().await;

    // First check if table exists to prevent unnecessary queries
    if meta_table_exists_internal(pool).await? {
        return Ok(());
    }

    // Use stronger uniqueness enforcement in schema
    let result = sqlx::query(
        r#"
        CREATE TABLE IF NOT EXISTS metadata (
            id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
            `key` VARCHAR(255) NOT NULL,
            value TEXT NOT NULL,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
            updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
            UNIQUE KEY unique_key (`key`),
            INDEX idx_metadata_key (`key`)
        ) ENGINE=InnoDB
        "#,
    )
    .execute(pool)
    .await
    .context("Error creating metadata table")?;

    log::info!("Successfully created metadata table");

    // After creating the table, ensure no duplicates exist
    cleanup_duplicate_keys_internal(pool).await?;

    Ok(())
}

/// Retrieves a metadata value by its key.
///
/// This function performs a simple lookup in the metadata table to retrieve
/// the value associated with the provided key.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `key` - The unique key whose value to retrieve
///
/// # Returns
///
/// * `Ok(String)` - Successfully retrieved the value for the key
/// * `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist
///
/// # Error Handling
///
/// Returns an error if the key doesn't exist in the metadata table or if a database
/// error occurs during the query execution.
///
/// # Concurrency
///
/// This function doesn't acquire the metadata mutex since it only performs a read
/// operation, which doesn't risk data corruption.
pub async fn get_meta_value(pool: &Pool<MySql>, key: &str) -> Result<String> {
    // No need for mutex here since we're only reading
    let value = sqlx::query_scalar::<_, String>("SELECT value FROM metadata WHERE `key` = ?")
        .bind(key)
        .fetch_one(pool)
        .await
        .context(format!("Failed to fetch metadata value for key '{}'", key))?;

    Ok(value)
}

/// Sets a metadata value for a specific key.
///
/// This function stores a key-value pair in the metadata table. If the key already
/// exists, its value is updated. The operation is performed atomically within a
/// transaction and is protected by a mutex to prevent concurrent modifications.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `key` - The unique key to associate with the value
/// * `value` - The value to store
///
/// # Returns
///
/// * `Ok(())` - Successfully stored the key-value pair
/// * `Err(anyhow::Error)` - Failed to store the key-value pair
///
/// # Concurrency
///
/// This function acquires the global metadata mutex to ensure thread safety
/// when multiple threads attempt to modify the same key.
///
/// # Transaction Handling
///
/// This function uses a database transaction that:
/// 1. Deletes any existing entries with the same key
/// 2. Inserts the new key-value pair
///
/// If any part of this operation fails, the entire transaction is rolled back,
/// preserving data consistency.
pub async fn set_meta_value(pool: &Pool<MySql>, key: &str, value: &str) -> Result<()> {
    // Acquire a lock to ensure only one thread can modify a key at a time
    let _lock = METADATA_MUTEX.lock().await;

    // Use a transaction to ensure atomicity
    let mut tx = pool.begin().await.context("Failed to begin transaction")?;

    // First delete any existing entries with this key to ensure no duplicates
    sqlx::query("DELETE FROM metadata WHERE `key` = ?")
        .bind(key)
        .execute(&mut *tx)
        .await
        .context(format!(
            "Failed to delete existing metadata entry for key '{}'",
            key
        ))?;

    // Then insert the new value
    sqlx::query("INSERT INTO metadata (`key`, value) VALUES (?, ?)")
        .bind(key)
        .bind(value)
        .execute(&mut *tx)
        .await
        .context(format!("Failed to insert metadata value for key '{}'", key))?;

    // Commit the transaction
    tx.commit().await.context("Failed to commit transaction")?;

    Ok(())
}

/// Internal function to check if the metadata table exists.
///
/// This function checks if the metadata table exists in the current database
/// without acquiring the metadata mutex. It's intended for internal use by
/// functions that already hold the mutex.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(bool)` - True if the table exists, false otherwise
/// * `Err(anyhow::Error)` - Failed to check if the table exists
///
/// # Note
///
/// This is an internal function not protected by the metadata mutex.
/// It should only be called from functions that already hold the mutex
/// or where concurrent access is not a concern.
async fn meta_table_exists_internal(pool: &Pool<MySql>) -> Result<bool> {
    let table_exists = sqlx::query_scalar::<_, i64>(
        "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema = DATABASE() AND table_name = 'metadata'"
    )
    .fetch_one(pool)
    .await
    .context("Failed to check if metadata table exists")?;

    Ok(table_exists > 0)
}

/// Checks if the metadata table exists in the database.
///
/// This function provides a thread-safe way to check if the metadata table
/// has been created in the database.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(bool)` - True if the table exists, false otherwise
/// * `Err(anyhow::Error)` - Failed to check if the table exists
///
/// # Concurrency
///
/// This function doesn't acquire the metadata mutex since it only performs a read
/// operation, which doesn't risk data corruption.
pub async fn meta_table_exists(pool: &Pool<MySql>) -> Result<bool> {
    // No need for mutex here since we're only reading
    meta_table_exists_internal(pool).await
}

/// Internal function to clean up duplicate metadata keys.
///
/// This function identifies and resolves duplicate keys in the metadata table
/// by keeping only the most recently updated entry for each key. It's intended
/// for internal use by functions that already hold the metadata mutex.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(usize)` - Number of duplicate entries that were removed
/// * `Err(anyhow::Error)` - Failed to clean up duplicate keys
///
/// # Process
///
/// For each key with multiple entries, this function:
/// 1. Identifies the most recently updated entry by `updated_at` timestamp
/// 2. Deletes all other entries with the same key
/// 3. Logs a warning if duplicates were found
///
/// # Note
///
/// This is an internal function not protected by the metadata mutex.
/// It should only be called from functions that already hold the mutex.
async fn cleanup_duplicate_keys_internal(pool: &Pool<MySql>) -> Result<usize> {
    // Find duplicate keys
    let duplicates = sqlx::query_as::<_, (String,)>(
        r#"
        SELECT `key` FROM metadata 
        GROUP BY `key` 
        HAVING COUNT(*) > 1
        "#,
    )
    .fetch_all(pool)
    .await
    .context("Failed to fetch duplicate keys")?;

    let mut cleaned_count = 0;

    // For each duplicate key, keep only the latest entry
    for (key,) in duplicates {
        let mut tx = pool.begin().await?;

        // Get the ID of the most recently updated entry
        let latest_id = sqlx::query_scalar::<_, i64>(
            "SELECT id FROM metadata WHERE `key` = ? ORDER BY updated_at DESC LIMIT 1",
        )
        .bind(&key)
        .fetch_one(&mut *tx)
        .await
        .context(format!("Failed to get latest entry ID for key '{}'", key))?;

        // Delete all entries with this key except the latest one
        let deleted = sqlx::query("DELETE FROM metadata WHERE `key` = ? AND id != ?")
            .bind(&key)
            .bind(latest_id)
            .execute(&mut *tx)
            .await
            .context(format!(
                "Failed to delete duplicate entries for key '{}'",
                key
            ))?;

        cleaned_count += deleted.rows_affected() as usize;

        tx.commit().await.context("Failed to commit transaction")?;

        if cleaned_count > 0 {
            log::warn!(
                "Cleaned up {} duplicate entries for key '{}'",
                cleaned_count,
                key
            );
        }
    }

    Ok(cleaned_count)
}

/// Cleans up duplicate metadata keys in a thread-safe manner.
///
/// This function provides a public, mutex-protected interface to clean up
/// duplicate keys in the metadata table. It ensures that only one thread
/// can perform this operation at a time.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(usize)` - Number of duplicate entries that were removed
/// * `Err(anyhow::Error)` - Failed to clean up duplicate keys
///
/// # Concurrency
///
/// This function acquires the global metadata mutex to ensure thread safety
/// when cleaning up duplicate keys.
///
/// # Use Cases
///
/// This function is useful for:
/// - Periodic maintenance of the metadata table
/// - Resolving inconsistencies that might have been introduced by bugs
/// - Cleaning up after schema migrations or application upgrades
pub async fn cleanup_duplicate_keys(pool: &Pool<MySql>) -> Result<usize> {
    let _lock = METADATA_MUTEX.lock().await;
    cleanup_duplicate_keys_internal(pool).await
}

/// Initializes the metadata system, ensuring the table exists and is clean.
///
/// This function provides a safe way to initialize the metadata system by:
/// 1. Creating the metadata table if it doesn't exist
/// 2. Cleaning up any duplicate keys that might exist
///
/// It's designed to be called during application startup to ensure the metadata
/// system is in a consistent state before it's used.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(())` - Successfully initialized the metadata system
/// * `Err(anyhow::Error)` - Failed to initialize the metadata system
///
/// # Concurrency
///
/// This function acquires the global metadata mutex to ensure thread safety
/// during initialization.
///
/// # Warning
///
/// If duplicate keys are found and cleaned up during initialization, an error
/// is logged as this could indicate issues with the application's use of the
/// metadata API.
pub async fn initialize_metadata_system(pool: &Pool<MySql>) -> Result<()> {
    let _lock = METADATA_MUTEX.lock().await;

    // Create table if it doesn't exist
    if !meta_table_exists_internal(pool).await? {
        // Use direct query execution to create table
        sqlx::query(
            r#"
            CREATE TABLE IF NOT EXISTS metadata (
                id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
                `key` VARCHAR(255) NOT NULL,
                value TEXT NOT NULL,
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
                UNIQUE KEY unique_key (`key`),
                INDEX idx_metadata_key (`key`)
            ) ENGINE=InnoDB
            "#,
        )
        .execute(pool)
        .await
        .context("Error creating metadata table")?;

        log::info!("Successfully created metadata table");
    }

    // Always clean up any duplicates that may exist
    let cleaned = cleanup_duplicate_keys_internal(pool).await?;
    if cleaned > 0 {
        log::error!("Cleaned up {} total duplicate metadata entries during initialization, this could indicate issues with your usage of the matadata API", cleaned);
    }

    Ok(())
}

/// Cache implementation for metadata to reduce database access.
///
/// This cache maintains an in-memory copy of metadata values to minimize
/// database queries. It provides methods to get and set values, as well as
/// to refresh the entire cache from the database.
///
/// # Fields
///
/// * `pool` - Database connection pool for executing queries
/// * `cache` - In-memory hash map storing key-value pairs
///
/// # Thread Safety
///
/// This struct is not thread-safe on its own and should either be used from a
/// single thread or wrapped in a synchronization primitive like `Arc<Mutex<MetadataCache>>`.
///
/// # Performance Considerations
///
/// The cache can significantly reduce database load for frequently accessed
/// metadata values, but it can become stale if other processes modify the
/// metadata table directly. Use `refresh_cache` periodically or after expected
/// external changes.
pub struct MetadataCache {
    /// Database connection pool for executing queries
    pool: Pool<MySql>,
    /// In-memory cache of metadata key-value pairs
    cache: HashMap<String, String>,
}

impl MetadataCache {
    /// Creates a new metadata cache with an empty cache and the provided database pool.
    ///
    /// # Arguments
    ///
    /// * `pool` - Database connection pool for executing queries
    ///
    /// # Returns
    ///
    /// A new `MetadataCache` instance with an empty cache
    pub fn new(pool: Pool<MySql>) -> Self {
        Self {
            pool,
            cache: HashMap::new(),
        }
    }

    /// Retrieves a metadata value by its key, using the cache when possible.
    ///
    /// This method first checks the in-memory cache for the requested key.
    /// If the key is not found in the cache, it queries the database and
    /// updates the cache with the result.
    ///
    /// # Arguments
    ///
    /// * `key` - The unique key whose value to retrieve
    ///
    /// # Returns
    ///
    /// * `Ok(String)` - Successfully retrieved the value for the key
    /// * `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist
    ///
    /// # Cache Behavior
    ///
    /// This method:
    /// - Returns cached values without querying the database when possible
    /// - Automatically populates the cache with values fetched from the database
    /// - Does not refresh existing cache entries (use `refresh_cache` for that)
    pub async fn get(&mut self, key: &str) -> Result<String> {
        // Check cache first
        if let Some(value) = self.cache.get(key) {
            return Ok(value.clone());
        }

        // If not in cache, get from database
        let value = get_meta_value(&self.pool, key).await?;

        // Store in cache
        self.cache.insert(key.to_string(), value.clone());

        Ok(value)
    }

    /// Sets a metadata value for a specific key and updates the cache.
    ///
    /// This method updates both the database and the in-memory cache with
    /// the new key-value pair. This ensures that subsequent `get` calls
    /// will return the updated value without requiring a database query.
    ///
    /// # Arguments
    ///
    /// * `key` - The unique key to associate with the value
    /// * `value` - The value to store
    ///
    /// # Returns
    ///
    /// * `Ok(())` - Successfully stored the key-value pair
    /// * `Err(anyhow::Error)` - Failed to store the key-value pair
    ///
    /// # Error Handling
    ///
    /// If the database update fails, the cache is not updated, ensuring
    /// consistency between the cache and the database.
    pub async fn set(&mut self, key: &str, value: &str) -> Result<()> {
        // Update database
        set_meta_value(&self.pool, key, value).await?;

        // Update cache
        self.cache.insert(key.to_string(), value.to_string());

        Ok(())
    }

    /// Refreshes the entire cache from the database.
    ///
    /// This method clears the in-memory cache and reloads all metadata entries
    /// from the database. It's useful when the cache might be stale due to
    /// external changes to the metadata table.
    ///
    /// # Returns
    ///
    /// * `Ok(())` - Successfully refreshed the cache
    /// * `Err(anyhow::Error)` - Failed to refresh the cache
    ///
    /// # Use Cases
    ///
    /// This method is particularly useful in scenarios such as:
    /// - After application startup to prime the cache
    /// - After scheduled maintenance that might have modified metadata
    /// - When cache staleness is detected or suspected
    /// - Periodically in long-running applications to ensure cache freshness
    pub async fn refresh_cache(&mut self) -> Result<()> {
        // Clear cache
        self.cache.clear();

        // Get all metadata entries
        let entries = sqlx::query_as::<_, (String, String)>("SELECT `key`, value FROM metadata")
            .fetch_all(&self.pool)
            .await
            .context("Failed to fetch metadata entries for cache refresh")?;

        // Populate cache
        for (key, value) in entries {
            self.cache.insert(key, value);
        }

        Ok(())
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/mod.rs:

pub mod app;
pub mod audit_log;
pub mod build;
pub mod deployment;
pub mod instance;
pub mod metadata;
pub mod org;
pub mod permission;
pub mod region;
pub mod user;
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/org.rs:

use super::super::tables::Org;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Retrieves all organizations in the system, ordered by creation time.
///
/// This function fetches all organization records from the database, with
/// the most recently created organizations first. It provides a complete view
/// of all organizations in the system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(Vec<Org>)` - Successfully retrieved list of organizations
/// * `Err(anyhow::Error)` - Failed to fetch organizations
///
/// # Use Cases
///
/// Common use cases include:
/// - Administrative dashboards showing all organizations
/// - System-wide reports and analytics
/// - Multi-tenant application management
pub async fn list_orgs(pool: &Pool<MySql>) -> anyhow::Result<Vec<Org>> {
    let orgs = sqlx::query_as::<_, Org>("SELECT * FROM orgs ORDER BY created_at DESC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch organizations")?;

    Ok(orgs)
}

/// Retrieves a specific organization by its unique identifier.
///
/// This function fetches detailed information about a single organization record.
/// It's typically used when specific organization details are needed, such as
/// for displaying organization profiles or handling organization-specific operations.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the organization to retrieve
///
/// # Returns
///
/// * `Ok(Org)` - Successfully retrieved organization information
/// * `Err(anyhow::Error)` - Failed to fetch organization (including if not found)
///
/// # Error Handling
///
/// Returns an error if no organization with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_org_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Org> {
    let org = sqlx::query_as::<_, Org>("SELECT * FROM orgs WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch organization")?;

    Ok(org)
}

/// Creates a new organization in the system.
///
/// This function inserts a new organization record with the provided name.
/// It uses a transaction to ensure data consistency during the creation process.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `name` - Name of the new organization
///
/// # Returns
///
/// * `Ok(Org)` - Successfully created organization record
/// * `Err(anyhow::Error)` - Failed to create organization record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// The created organization will have system-generated values for:
/// - `id` - Auto-incremented primary key
/// - `created_at` - Timestamp of creation
/// - `updated_at` - Initially same as creation timestamp
pub async fn create_org(pool: &Pool<MySql>, name: &str) -> anyhow::Result<Org> {
    let mut tx = pool.begin().await?;

    let org = sqlx::query_as::<_, Org>("INSERT INTO orgs (name) VALUES (?)")
        .bind(name)
        .fetch_one(&mut *tx)
        .await
        .context("Failed to create organization")?;

    tx.commit().await?;
    Ok(org)
}

/// Updates an existing organization's information.
///
/// This function modifies an organization record with the provided name.
/// It also updates the `updated_at` timestamp to reflect the modification time.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the organization to update
/// * `name` - New name for the organization
///
/// # Returns
///
/// * `Ok(Org)` - Successfully updated organization record
/// * `Err(anyhow::Error)` - Failed to update organization
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Error Handling
///
/// Returns an error if no organization with the given ID exists or if a database
/// error occurs during the update operation.
pub async fn update_org(pool: &Pool<MySql>, id: i64, name: &str) -> anyhow::Result<Org> {
    let mut tx = pool.begin().await?;

    let org = sqlx::query_as::<_, Org>(
        "UPDATE orgs SET name = ?, updated_at = CURRENT_TIMESTAMP WHERE id = ?",
    )
    .bind(name)
    .bind(id)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to update organization")?;

    tx.commit().await?;
    Ok(org)
}

/// Deletes an organization from the system.
///
/// This function permanently removes an organization record from the database.
/// It should be used with caution, as it typically has significant implications
/// for associated data and user access.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the organization to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the organization
/// * `Err(anyhow::Error)` - Failed to delete the organization
///
/// # Warning
///
/// This operation is irreversible. Consider the implications before deleting
/// organizations, especially those with active users or resources.
///
/// # Important
///
/// This function only deletes the organization record itself. It does not cascade
/// delete related records such as organization members, applications, or other
/// resources associated with the organization. Consider implementing cascading
/// delete logic or foreign key constraints if needed.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_org(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM orgs WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete organization")?;

    tx.commit().await?;
    Ok(())
}

/// Adds a user as a member of an organization with a specific role.
///
/// This function creates a relationship between a user and an organization,
/// assigning the user a role within that organization. This role typically
/// determines the user's permissions and access level within the organization.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `org_id` - Unique identifier of the organization
/// * `user_id` - Unique identifier of the user to add
/// * `role` - Role to assign to the user within the organization (e.g., "admin", "member")
///
/// # Returns
///
/// * `Ok(())` - Successfully added the user to the organization
/// * `Err(anyhow::Error)` - Failed to add the user to the organization
///
/// # Uniqueness
///
/// This function assumes that the combination of `org_id` and `user_id`
/// must be unique in the orgmember table. If a user is already a member
/// of the organization, the operation will fail with a unique constraint violation.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn add_org_member(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
    role: &str,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("INSERT INTO orgmember (org_id, user_id, role) VALUES (?, ?, ?)")
        .bind(org_id)
        .bind(user_id)
        .bind(role)
        .execute(&mut *tx)
        .await
        .context("Failed to add organization member")?;

    tx.commit().await?;
    Ok(())
}

/// Removes a user from an organization.
///
/// This function deletes the relationship between a user and an organization,
/// effectively revoking the user's membership and access to the organization's resources.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `org_id` - Unique identifier of the organization
/// * `user_id` - Unique identifier of the user to remove
///
/// # Returns
///
/// * `Ok(())` - Successfully removed the user from the organization
/// * `Err(anyhow::Error)` - Failed to remove the user from the organization
///
/// # Important
///
/// This function only removes the membership relationship. It does not perform any
/// cleanup of resources owned by or associated with the user within the organization.
/// Additional logic may be needed to handle resource ownership transfer or deletion.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn remove_org_member(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM orgmember WHERE org_id = ? AND user_id = ?")
        .bind(org_id)
        .bind(user_id)
        .execute(&mut *tx)
        .await
        .context("Failed to remove organization member")?;

    tx.commit().await?;
    Ok(())
}

/// Updates a user's role within an organization.
///
/// This function modifies the role assigned to a user within an organization,
/// which typically affects their permissions and access level. This is useful
/// for promoting or demoting users within the organization's hierarchy.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `org_id` - Unique identifier of the organization
/// * `user_id` - Unique identifier of the user whose role to update
/// * `role` - New role to assign to the user (e.g., "admin", "member")
///
/// # Returns
///
/// * `Ok(())` - Successfully updated the user's role
/// * `Err(anyhow::Error)` - Failed to update the user's role
///
/// # Error Handling
///
/// Returns an error if the user is not a member of the organization or if a database
/// error occurs during the update operation.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Authorization Considerations
///
/// This function only performs the database operation to update a role. It does not
/// implement any authorization logic to determine if the requesting user has permission
/// to change roles. Such checks should be implemented in the business logic layer.
pub async fn update_org_member_role(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
    role: &str,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("UPDATE orgmember SET role = ? WHERE org_id = ? AND user_id = ?")
        .bind(role)
        .bind(org_id)
        .bind(user_id)
        .execute(&mut *tx)
        .await
        .context("Failed to update organization member role")?;

    tx.commit().await?;
    Ok(())
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/permission.rs:

use super::super::tables::{Permission, Role};
use anyhow::Context;
use sqlx::{MySql, Pool};

//=============================================================================
// Role Operations
//=============================================================================

/// Retrieves all roles in the system, ordered by creation time.
///
/// This function fetches all role records from the database, with
/// the most recently created roles first. It provides a complete view
/// of all roles defined in the system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(Vec<Role>)` - Successfully retrieved list of roles
/// * `Err(anyhow::Error)` - Failed to fetch roles
///
/// # Use Cases
///
/// Common use cases include:
/// - Administrative interfaces for role management
/// - Role selection dropdowns in user management interfaces
/// - System audit and compliance reporting
pub async fn list_roles(pool: &Pool<MySql>) -> anyhow::Result<Vec<Role>> {
    let roles = sqlx::query_as::<_, Role>("SELECT * FROM roles ORDER BY created_at DESC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch roles")?;

    Ok(roles)
}

/// Retrieves a specific role by its unique identifier.
///
/// This function fetches detailed information about a single role record.
/// It's typically used when specific role details are needed, such as
/// for displaying role information or editing role properties.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the role to retrieve
///
/// # Returns
///
/// * `Ok(Role)` - Successfully retrieved role information
/// * `Err(anyhow::Error)` - Failed to fetch role (including if not found)
///
/// # Error Handling
///
/// Returns an error if no role with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_role_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Role> {
    let role = sqlx::query_as::<_, Role>("SELECT * FROM roles WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch role")?;

    Ok(role)
}

/// Creates a new role in the system.
///
/// This function inserts a new role record with the provided name and description.
/// Roles are a fundamental component of the role-based access control (RBAC) system,
/// used to group related permissions and assign them to users.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `name` - Name of the new role (should be unique and descriptive)
/// * `description` - Optional description explaining the role's purpose
///
/// # Returns
///
/// * `Ok(Role)` - Successfully created role record
/// * `Err(anyhow::Error)` - Failed to create role record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// Creating a role doesn't automatically assign any permissions to it.
/// Use `assign_permission_to_role` to associate permissions with the newly created role.
pub async fn create_role(
    pool: &Pool<MySql>,
    name: &str,
    description: Option<&str>,
) -> anyhow::Result<Role> {
    let mut tx = pool.begin().await?;

    let role = sqlx::query_as::<_, Role>("INSERT INTO roles (name, description) VALUES (?, ?)")
        .bind(name)
        .bind(description)
        .fetch_one(&mut *tx)
        .await
        .context("Failed to create role")?;

    tx.commit().await?;
    Ok(role)
}

/// Updates an existing role's information.
///
/// This function modifies a role record with the provided name and/or description.
/// It supports partial updates, allowing you to update only the fields that need changing.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the role to update
/// * `name` - Optional new name for the role
/// * `description` - Optional new description for the role
///
/// # Returns
///
/// * `Ok(Role)` - Successfully updated role record
/// * `Err(anyhow::Error)` - Failed to update role
///
/// # Dynamic Query Building
///
/// This function dynamically builds an SQL query based on which parameters are provided.
/// Only the fields specified with Some values will be updated, while None values are ignored.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn update_role(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    description: Option<&str>,
) -> anyhow::Result<Role> {
    let mut tx = pool.begin().await?;

    // Start with base query
    let mut query = String::from("UPDATE roles SET id = id");

    // Add clauses for provided fields
    if let Some(name) = name {
        query.push_str(", name = ?");
    }
    if let Some(description) = description {
        query.push_str(", description = ?");
    }

    // Add WHERE clause
    query.push_str(" WHERE id = ?");

    // Prepare the query
    let mut db_query = sqlx::query_as::<_, Role>(&query);

    // Bind parameters for provided fields
    if let Some(name) = name {
        db_query = db_query.bind(name);
    }
    if let Some(description) = description {
        db_query = db_query.bind(description);
    }

    // Bind the ID parameter
    db_query = db_query.bind(id);

    // Execute the query
    let role = db_query
        .fetch_one(&mut *tx)
        .await
        .context("Failed to update role")?;

    tx.commit().await?;
    Ok(role)
}

/// Deletes a role from the system.
///
/// This function permanently removes a role record from the database.
/// It should be used with caution, as it affects user permissions and
/// may impact system access for users with this role.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the role to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the role
/// * `Err(anyhow::Error)` - Failed to delete the role
///
/// # Warning
///
/// This operation is irreversible. Before deleting a role, consider:
/// - Users with this role will lose the associated permissions
/// - Relationships in role_user and permissions_role tables may need to be cleaned up
/// - System functionality may be affected if critical roles are removed
///
/// # Important
///
/// Depending on the database schema, this operation may:
/// - Fail if foreign key constraints are enforced and the role is in use
/// - Leave orphaned records if cascading deletes are not configured
/// - Remove user access to system features
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_role(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM roles WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete role")?;

    tx.commit().await?;
    Ok(())
}

//=============================================================================
// Permission Operations
//=============================================================================

/// Retrieves all permissions in the system, ordered by ID.
///
/// This function fetches all permission records from the database, providing
/// a complete view of all defined permissions in the system. The results are
/// ordered by ID in ascending order, which typically reflects the order in
/// which permissions were created.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
/// * `Err(anyhow::Error)` - Failed to fetch permissions
///
/// # Use Cases
///
/// Common use cases include:
/// - Administrative interfaces for permission management
/// - Permission assignment interfaces when configuring roles
/// - System audit and compliance reporting
pub async fn list_permissions(pool: &Pool<MySql>) -> anyhow::Result<Vec<Permission>> {
    let permissions = sqlx::query_as::<_, Permission>("SELECT * FROM permissions ORDER BY id ASC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch permissions")?;

    Ok(permissions)
}

/// Retrieves a specific permission by its unique identifier.
///
/// This function fetches detailed information about a single permission record.
/// It's typically used when specific permission details are needed, such as
/// for displaying permission information or checking permission properties.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the permission to retrieve
///
/// # Returns
///
/// * `Ok(Permission)` - Successfully retrieved permission information
/// * `Err(anyhow::Error)` - Failed to fetch permission (including if not found)
///
/// # Error Handling
///
/// Returns an error if no permission with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_permission_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Permission> {
    let permission = sqlx::query_as::<_, Permission>("SELECT * FROM permissions WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch permission")?;

    Ok(permission)
}

/// Creates a new permission in the system.
///
/// This function inserts a new permission record with the provided name,
/// description, and resource type. Permissions are a fundamental component
/// of the role-based access control (RBAC) system, representing specific
/// actions that can be performed on system resources.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `name` - Name of the new permission (should be unique and descriptive)
/// * `description` - Optional description explaining the permission's purpose
/// * `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")
///
/// # Returns
///
/// * `Ok(Permission)` - Successfully created permission record
/// * `Err(anyhow::Error)` - Failed to create permission record
///
/// # Permission Naming
///
/// Permission names are typically formatted as verb-noun pairs describing an action
/// on a resource type, such as "create-app", "read-user", or "deploy-application".
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// Creating a permission doesn't automatically assign it to any roles.
/// Use `assign_permission_to_role` to associate the permission with roles.
pub async fn create_permission(
    pool: &Pool<MySql>,
    name: &str,
    description: Option<String>,
    resource_type: String,
) -> anyhow::Result<Permission> {
    let mut tx = pool.begin().await?;

    let permission = sqlx::query_as::<_, Permission>(
        "INSERT INTO permissions (name, description, resource_type) VALUES (?, ?, ?)",
    )
    .bind(name)
    .bind(description)
    .bind(resource_type)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create permission")?;

    tx.commit().await?;
    Ok(permission)
}

/// Updates an existing permission's information.
///
/// This function modifies a permission record with the provided name,
/// description, and/or resource type. It supports partial updates,
/// allowing you to update only the fields that need changing.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the permission to update
/// * `name` - Optional new name for the permission
/// * `description` - Optional new description for the permission
/// * `resource_type` - Optional new resource type for the permission
///
/// # Returns
///
/// * `Ok(Permission)` - Successfully updated permission record
/// * `Err(anyhow::Error)` - Failed to update permission
///
/// # Dynamic Query Building
///
/// This function dynamically builds an SQL query based on which parameters
/// are provided. Only the fields specified with Some values will be updated,
/// while None values are ignored.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Important
///
/// Changing a permission's properties may affect the behavior of the RBAC system.
/// Consider the impact on existing roles and users before making changes,
/// especially to the name or resource_type fields.
pub async fn update_permission(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    description: Option<&str>,
    resource_type: Option<&str>,
) -> anyhow::Result<Permission> {
    // Define which fields are being updated
    let update_fields = [
        (name.is_some(), "name = ?"),
        (description.is_some(), "description = ?"),
        (resource_type.is_some(), "resource_type = ?"),
    ];

    // Build update query with only the fields that have values
    let field_clauses = update_fields
        .iter()
        .filter(|(has_value, _)| *has_value)
        .enumerate()
        .map(|(i, (_, field))| {
            if i == 0 {
                format!(" SET {}", field)
            } else {
                format!(", {}", field)
            }
        })
        .collect::<String>();

    let query = format!("UPDATE permissions{} WHERE id = ?", field_clauses);

    // Start binding parameters
    let mut db_query = sqlx::query_as::<_, Permission>(&query);

    // Bind parameters
    if let Some(val) = name {
        db_query = db_query.bind(val);
    }
    if let Some(val) = description {
        db_query = db_query.bind(val);
    }
    if let Some(val) = resource_type {
        db_query = db_query.bind(val);
    }

    // Bind the ID parameter
    db_query = db_query.bind(id);

    // Execute the query in a transaction
    let mut tx = pool.begin().await?;
    let permission = db_query
        .fetch_one(&mut *tx)
        .await
        .context("Failed to update permission")?;

    tx.commit().await?;
    Ok(permission)
}

/// Deletes a permission from the system.
///
/// This function permanently removes a permission record from the database.
/// It should be used with caution, as it affects role capabilities and
/// may impact system access control.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the permission to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the permission
/// * `Err(anyhow::Error)` - Failed to delete the permission
///
/// # Warning
///
/// This operation is irreversible. Before deleting a permission, consider:
/// - Roles with this permission will lose the associated capability
/// - Relationships in permissions_role table may need to be cleaned up
/// - System functionality may be affected if critical permissions are removed
///
/// # Important
///
/// Depending on the database schema, this operation may:
/// - Fail if foreign key constraints are enforced and the permission is in use
/// - Leave orphaned records if cascading deletes are not configured
/// - Affect user access to system features
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_permission(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM permissions WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete permission")?;

    tx.commit().await?;
    Ok(())
}

//=============================================================================
// Role-Permission Operations
//=============================================================================

/// Assigns a permission to a role.
///
/// This function creates an association between a permission and a role,
/// granting the capability represented by the permission to users who have
/// the specified role. This is a core operation in the RBAC system for
/// building role capabilities.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `permission_id` - Unique identifier of the permission to assign
/// * `role_id` - Unique identifier of the role to receive the permission
///
/// # Returns
///
/// * `Ok(())` - Successfully assigned the permission to the role
/// * `Err(anyhow::Error)` - Failed to assign the permission
///
/// # Uniqueness
///
/// This function assumes that the combination of `permission_id` and `role_id`
/// must be unique in the permissions_role table. If this association already
/// exists, the operation will fail with a unique constraint violation.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// After this operation, all users who have the specified role will effectively
/// gain the assigned permission.
pub async fn assign_permission_to_role(
    pool: &Pool<MySql>,
    permission_id: i64,
    role_id: i64,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("INSERT INTO permissions_role (permissions_id, role_id) VALUES (?, ?)")
        .bind(permission_id)
        .bind(role_id)
        .execute(&mut *tx)
        .await
        .context("Failed to assign permission to role")?;

    tx.commit().await?;
    Ok(())
}

/// Removes a permission from a role.
///
/// This function deletes the association between a permission and a role,
/// revoking the capability represented by the permission from users who have
/// the specified role. This is used to adjust role capabilities in the RBAC system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `permission_id` - Unique identifier of the permission to remove
/// * `role_id` - Unique identifier of the role from which to remove the permission
///
/// # Returns
///
/// * `Ok(())` - Successfully removed the permission from the role
/// * `Err(anyhow::Error)` - Failed to remove the permission
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// After this operation, users who have the specified role will no longer have the
/// capability granted by this permission, unless they have another role that includes it.
pub async fn remove_permission_from_role(
    pool: &Pool<MySql>,
    permission_id: i64,
    role_id: i64,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM permissions_role WHERE permissions_id = ? AND role_id = ?")
        .bind(permission_id)
        .bind(role_id)
        .execute(&mut *tx)
        .await
        .context("Failed to remove permission from role")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves all permissions associated with a specific role.
///
/// This function fetches all permissions that have been assigned to a given role.
/// It's useful for displaying role capabilities or checking the full set of
/// permissions granted by a particular role.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `role_id` - Unique identifier of the role whose permissions to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Permission>)` - Successfully retrieved list of permissions for the role
/// * `Err(anyhow::Error)` - Failed to fetch role permissions
///
/// # Query Details
///
/// This function performs a JOIN operation between the permissions and permissions_role
/// tables to find all permissions associated with the specified role.
pub async fn get_role_permissions(
    pool: &Pool<MySql>,
    role_id: i64,
) -> anyhow::Result<Vec<Permission>> {
    let permissions = sqlx::query_as::<_, Permission>(
        r#"SELECT p.* FROM permissions p
        JOIN permissions_role pr ON p.id = pr.permissions_id
        WHERE pr.role_id = ?
        ORDER BY p.created_at DESC"#,
    )
    .bind(role_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch role permissions")?;

    Ok(permissions)
}

//=============================================================================
// User-Role Operations
//=============================================================================

/// Assigns a role to a user.
///
/// This function creates an association between a user and a role,
/// granting the user all permissions associated with that role.
/// This is a core operation in the RBAC system for controlling user access.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Unique identifier of the user to receive the role
/// * `role_id` - Unique identifier of the role to assign
///
/// # Returns
///
/// * `Ok(())` - Successfully assigned the role to the user
/// * `Err(anyhow::Error)` - Failed to assign the role
///
/// # Uniqueness
///
/// This function assumes that the combination of `user_id` and `role_id`
/// must be unique in the role_user table. If this association already exists,
/// the operation will fail with a unique constraint violation.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// After this operation, the user will have all permissions associated with
/// the assigned role, as determined by the permissions_role table.
pub async fn assign_role_to_user(
    pool: &Pool<MySql>,
    user_id: i64,
    role_id: i64,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("INSERT INTO role_user (user_id, role_id) VALUES (?, ?)")
        .bind(user_id)
        .bind(role_id)
        .execute(&mut *tx)
        .await
        .context("Failed to assign role to user")?;

    tx.commit().await?;
    Ok(())
}

/// Removes a role from a user.
///
/// This function deletes the association between a user and a role,
/// revoking all permissions granted by that role from the user.
/// This is used to adjust user access in the RBAC system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Unique identifier of the user from whom to remove the role
/// * `role_id` - Unique identifier of the role to remove
///
/// # Returns
///
/// * `Ok(())` - Successfully removed the role from the user
/// * `Err(anyhow::Error)` - Failed to remove the role
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// After this operation, the user will no longer have the permissions granted
/// by this role, unless they have other roles that include the same permissions.
pub async fn remove_role_from_user(
    pool: &Pool<MySql>,
    user_id: i64,
    role_id: i64,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM role_user WHERE user_id = ? AND role_id = ?")
        .bind(user_id)
        .bind(role_id)
        .execute(&mut *tx)
        .await
        .context("Failed to remove role from user")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves all roles assigned to a specific user.
///
/// This function fetches all roles that have been assigned to a given user.
/// It's useful for displaying user roles or checking role-based access control.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Unique identifier of the user whose roles to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Role>)` - Successfully retrieved list of roles for the user
/// * `Err(anyhow::Error)` - Failed to fetch user roles
///
/// # Query Details
///
/// This function performs a JOIN operation between the roles and role_user
/// tables to find all roles associated with the specified user.
pub async fn get_user_roles(pool: &Pool<MySql>, user_id: i64) -> anyhow::Result<Vec<Role>> {
    let roles = sqlx::query_as::<_, Role>(
        r#"SELECT r.* FROM roles r
        JOIN role_user ru ON r.id = ru.role_id
        WHERE ru.user_id = ?
        ORDER BY r.created_at DESC"#,
    )
    .bind(user_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch user roles")?;

    Ok(roles)
}

/// Retrieves all permissions effectively granted to a specific user.
///
/// This function computes the complete set of permissions a user has based on
/// all their assigned roles. It eliminates duplicate permissions when a user
/// has multiple roles that grant the same permission.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Unique identifier of the user whose permissions to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Permission>)` - Successfully retrieved list of user permissions
/// * `Err(anyhow::Error)` - Failed to fetch user permissions
///
/// # Query Details
///
/// This function performs multiple JOIN operations across the permissions,
/// permissions_role, and role_user tables to calculate the effective permissions
/// for a user based on all their assigned roles.
///
/// # Performance Considerations
///
/// This query can be relatively expensive in systems with many roles and permissions.
/// Consider caching the results when appropriate, especially for frequently accessed users.
pub async fn get_user_permissions(
    pool: &Pool<MySql>,
    user_id: i64,
) -> anyhow::Result<Vec<Permission>> {
    let permissions = sqlx::query_as::<_, Permission>(
        r#"SELECT DISTINCT p.* FROM permissions p
        JOIN permissions_role pr ON p.id = pr.permissions_id
        JOIN role_user ru ON pr.role_id = ru.role_id
        WHERE ru.user_id = ?
        ORDER BY p.created_at DESC"#,
    )
    .bind(user_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch user permissions")?;

    Ok(permissions)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/region.rs:

use super::super::tables::Region;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Retrieves a paginated list of deployment regions.
///
/// This function fetches regions from the database with optional pagination support.
/// Results are ordered by creation time with the most recently created regions first.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `limit` - Optional maximum number of regions to return (defaults to 100 if not specified)
/// * `offset` - Optional number of regions to skip (for pagination)
///
/// # Returns
///
/// * `Ok(Vec<Region>)` - Successfully retrieved list of regions
/// * `Err(anyhow::Error)` - Failed to fetch regions
///
/// # Dynamic Query Building
///
/// This function uses SQLx's QueryBuilder to dynamically construct a SQL query
/// based on whether pagination parameters are provided. This approach is more
/// efficient than building strings manually and protects against SQL injection.
///
/// # Pagination
///
/// When both `limit` and `offset` are provided, standard SQL pagination is applied.
/// If only `limit` is provided, just the first N records are returned.
/// If neither is provided, all regions are returned (with a safety limit of 100).
pub async fn list_regions(
    pool: &Pool<MySql>,
    limit: Option<i64>,
    offset: Option<i64>,
) -> anyhow::Result<Vec<Region>> {
    let mut query_builder =
        sqlx::QueryBuilder::new("SELECT * FROM regions ORDER BY created_at DESC");

    if limit.is_some() || offset.is_some() {
        query_builder.push(" LIMIT ");
        query_builder.push_bind(limit.unwrap_or(100));

        if offset.is_some() {
            query_builder.push(" OFFSET ");
            query_builder.push_bind(offset.unwrap());
        }
    }

    let query = query_builder.build_query_as::<Region>();

    let regions = query
        .fetch_all(pool)
        .await
        .context("Failed to fetch regions")?;

    Ok(regions)
}

/// Retrieves a specific region by its unique identifier.
///
/// This function fetches detailed information about a single region record.
/// It's typically used when specific region details are needed, such as
/// for displaying region information or resource allocation.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the region to retrieve
///
/// # Returns
///
/// * `Ok(Region)` - Successfully retrieved region information
/// * `Err(anyhow::Error)` - Failed to fetch region (including if not found)
///
/// # Error Handling
///
/// Returns an error if no region with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_region_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Region> {
    let region = sqlx::query_as::<_, Region>("SELECT * FROM regions WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch region")?;

    Ok(region)
}

/// Creates a new deployment region in the system.
///
/// This function registers a new region for application deployments.
/// Regions typically represent geographical deployment locations or
/// distinct cloud provider environments.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `name` - Name of the region (typically a geographical identifier like "us-east", "eu-west")
/// * `provider` - Cloud or infrastructure provider (e.g., "aws", "gcp", "azure", "on-prem")
/// * `status` - Initial status of the region (e.g., "provisioning", "active", "maintenance")
///
/// # Returns
///
/// * `Ok(Region)` - Successfully created region record
/// * `Err(anyhow::Error)` - Failed to create region record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Common Region States
///
/// Typical region status values include:
/// - "provisioning" - Region is being set up and not yet ready for deployments
/// - "active" - Region is fully operational and can accept deployments
/// - "maintenance" - Region is temporarily unavailable for new deployments
/// - "deprecated" - Region is being phased out, no new deployments accepted
/// - "unavailable" - Region is not currently operational
pub async fn create_region(
    pool: &Pool<MySql>,
    name: &str,
    provider: &str,
    status: &str,
) -> anyhow::Result<Region> {
    let mut tx = pool.begin().await?;

    let region = sqlx::query_as::<_, Region>(
        "INSERT INTO regions (name, provider, status) VALUES (?, ?, ?)",
    )
    .bind(name)
    .bind(provider)
    .bind(status)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create region")?;

    tx.commit().await?;
    Ok(region)
}

/// Updates the status of an existing deployment region.
///
/// This function changes the operational status of a region, which affects
/// whether new deployments can be directed to it. Status changes are critical
/// operations that can affect application availability and deployment strategies.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the region to update
/// * `status` - New status for the region (e.g., "active", "maintenance", "unavailable")
///
/// # Returns
///
/// * `Ok(Region)` - Successfully updated region record
/// * `Err(anyhow::Error)` - Failed to update region
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Operational Impact
///
/// Changing a region's status may have significant operational impacts:
/// - Setting to "maintenance" or "unavailable" prevents new deployments
/// - Status changes should be coordinated with deployment schedules
/// - Monitoring systems may need to be updated based on region status
/// - Load balancers may need reconfiguration after status changes
pub async fn update_region_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
) -> anyhow::Result<Region> {
    let mut tx = pool.begin().await?;

    let region = sqlx::query_as::<_, Region>("UPDATE regions SET status = ? WHERE id = ?")
        .bind(status)
        .bind(id)
        .fetch_one(&mut *tx)
        .await
        .context("Failed to update region status")?;

    tx.commit().await?;
    Ok(region)
}

/// Deletes a deployment region from the system.
///
/// This function permanently removes a region record from the database.
/// It should be used with extreme caution, as it may affect deployed applications
/// and infrastructure allocation.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the region to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the region
/// * `Err(anyhow::Error)` - Failed to delete the region
///
/// # Warning
///
/// This operation is irreversible and potentially dangerous. Instead of deleting
/// regions, consider changing their status to "deprecated" or "unavailable" first,
/// and ensure no active deployments exist in the region before deletion.
///
/// # Cascading Effects
///
/// Depending on the database schema and application logic:
/// - Deployed applications in this region may lose their region reference
/// - Foreign key constraints may prevent deletion if the region is in use
/// - Monitoring, billing, and operational systems may be affected
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_region(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM regions WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete region")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves all active deployment regions.
///
/// This function fetches all regions with a status of "active", indicating
/// they are available for new deployments. It's typically used for deployment
/// target selection and region availability displays.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(Vec<Region>)` - Successfully retrieved list of active regions
/// * `Err(anyhow::Error)` - Failed to fetch active regions
///
/// # Use Cases
///
/// Common use cases include:
/// - Populating region selection dropdowns in deployment interfaces
/// - Determining valid deployment targets for automated processes
/// - Calculating resource availability across active regions
/// - Health status dashboards showing operational deployment locations
///
/// # Query Details
///
/// Results are filtered by status="active" and ordered by creation time,
/// with the most recently created regions appearing first in the list.
pub async fn get_active_regions(pool: &Pool<MySql>) -> anyhow::Result<Vec<Region>> {
    let regions = sqlx::query_as::<_, Region>(
        "SELECT * FROM regions WHERE status = 'active' ORDER BY created_at DESC",
    )
    .fetch_all(pool)
    .await
    .context("Failed to fetch active regions")?;

    Ok(regions)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/user.rs:

use super::super::tables::User;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Retrieves all users in the system, ordered by creation time.
///
/// This function fetches all user records from the database, with
/// the most recently created users first. It provides a complete view
/// of all users registered in the system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(Vec<User>)` - Successfully retrieved list of users
/// * `Err(anyhow::Error)` - Failed to fetch users
///
/// # Use Cases
///
/// Common use cases include:
/// - Administrative dashboards showing all system users
/// - User management interfaces
/// - User activity reports and analytics
pub async fn list_users(pool: &Pool<MySql>) -> anyhow::Result<Vec<User>> {
    let users = sqlx::query_as::<_, User>("SELECT * FROM users ORDER BY created_at DESC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch users")?;

    Ok(users)
}

/// Retrieves a specific user by their unique identifier.
///
/// This function fetches detailed information about a single user record.
/// It's typically used when specific user details are needed, such as
/// for displaying user profiles or performing user-specific operations.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the user to retrieve
///
/// # Returns
///
/// * `Ok(User)` - Successfully retrieved user information
/// * `Err(anyhow::Error)` - Failed to fetch user (including if not found)
///
/// # Error Handling
///
/// Returns an error if no user with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_user_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<User> {
    let user = sqlx::query_as::<_, User>("SELECT * FROM users WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch user")?;

    Ok(user)
}

/// Retrieves a user by their email address.
///
/// This function fetches a user record based on their email address, which
/// serves as a unique identifier in many authentication and user management
/// scenarios. It's commonly used during login processes and for email verification.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `email` - Email address of the user to retrieve
///
/// # Returns
///
/// * `Ok(User)` - Successfully retrieved user information
/// * `Err(anyhow::Error)` - Failed to fetch user (including if not found)
///
/// # Error Handling
///
/// Returns an error if no user with the given email exists or if a database
/// error occurs during the query execution.
///
/// # Note
///
/// This function assumes email addresses are unique in the system. If your
/// database schema does not enforce this constraint, it's possible to retrieve
/// multiple users with the same email, in which case this function would return
/// the first match.
pub async fn get_user_by_email(pool: &Pool<MySql>, email: &str) -> anyhow::Result<User> {
    let user = sqlx::query_as::<_, User>("SELECT * FROM users WHERE email = ?")
        .bind(email)
        .fetch_one(pool)
        .await
        .context("Failed to fetch user by email")?;

    Ok(user)
}

/// Creates a new user in the system.
///
/// This function inserts a new user record with the provided information.
/// New users are created with the 'active' flag set to true by default.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `email` - User's email address (must be unique)
/// * `name` - User's display name
/// * `password` - User's password (should be pre-hashed for security)
/// * `salt` - Cryptographic salt used in the password hashing process
///
/// # Returns
///
/// * `Ok(User)` - Successfully created user record
/// * `Err(anyhow::Error)` - Failed to create user record
///
/// # Security Considerations
///
/// This function expects the password to be pre-hashed before being passed in.
/// It does not perform any password hashing itself, as this is typically handled
/// by a higher-level security service. Never pass plain text passwords to this function.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn create_user(
    pool: &Pool<MySql>,
    email: &str,
    name: &str,
    password: &str, // Should be pre-hashed
    salt: &str,
) -> anyhow::Result<User> {
    let mut tx = pool.begin().await?;

    let user = sqlx::query_as::<_, User>(
        r#"INSERT INTO users (
            email, name, password, salt, active
        ) VALUES (?, ?, ?, ?, true)"#,
    )
    .bind(email)
    .bind(name)
    .bind(password)
    .bind(salt)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create user")?;

    tx.commit().await?;
    Ok(user)
}

/// Updates an existing user's information.
///
/// This function modifies a user record with the provided information.
/// It supports partial updates, allowing you to update only the fields that need changing.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the user to update
/// * `name` - Optional new name for the user
/// * `email` - Optional new email address for the user
/// * `active` - Optional new active status for the user
///
/// # Returns
///
/// * `Ok(User)` - Successfully updated user record
/// * `Err(anyhow::Error)` - Failed to update user
///
/// # Dynamic Query Building
///
/// This function dynamically builds an SQL query based on which parameters are provided.
/// Only the fields specified with Some values will be updated, while None values are ignored.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// This function does not support updating passwords. Password updates should be
/// handled by a dedicated function with appropriate security measures.
pub async fn update_user(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    email: Option<&str>,
    active: Option<bool>,
) -> anyhow::Result<User> {
    let mut tx = pool.begin().await?;

    let mut query = String::from("UPDATE users SET updated_at = CURRENT_TIMESTAMP");

    if let Some(name) = name {
        query.push_str(", name = ?");
    }
    if let Some(email) = email {
        query.push_str(", email = ?");
    }
    if let Some(active) = active {
        query.push_str(", active = ?");
    }

    query.push_str(" WHERE id = ?");

    let mut db_query = sqlx::query_as::<_, User>(&query);

    if let Some(name) = name {
        db_query = db_query.bind(name);
    }
    if let Some(email) = email {
        db_query = db_query.bind(email);
    }
    if let Some(active) = active {
        db_query = db_query.bind(active);
    }

    db_query = db_query.bind(id);

    let user = db_query
        .fetch_one(&mut *tx)
        .await
        .context("Failed to update user")?;

    tx.commit().await?;
    Ok(user)
}

/// Deletes a user from the system.
///
/// This function permanently removes a user record from the database.
/// It should be used with caution, as it typically has significant implications
/// for data integrity and user experience.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the user to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the user
/// * `Err(anyhow::Error)` - Failed to delete the user
///
/// # Warning
///
/// This operation is irreversible. Consider the implications before deleting
/// users, especially those with existing data or relationships in the system.
/// For many applications, it may be preferable to deactivate users by setting
/// their 'active' flag to false rather than deleting them completely.
///
/// # Important
///
/// This function only deletes the user record itself. It does not cascade
/// delete related records such as user roles, permissions, or content created
/// by the user. Consider implementing cascading delete logic or foreign key
/// constraints if needed.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_user(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM users WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete user")?;

    tx.commit().await?;
    Ok(())
}

/// Authenticates a user using email and password.
///
/// This function attempts to retrieve a user record with the provided email
/// and hashed password combination. It's used during login processes to verify
/// user credentials.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `email` - Email address entered by the user
/// * `password` - Password entered by the user (should be pre-hashed)
///
/// # Returns
///
/// * `Ok(User)` - Successfully authenticated user
/// * `Err(anyhow::Error)` - Authentication failed or user doesn't exist
///
/// # Security Considerations
///
/// This function expects the password to be pre-hashed before being passed in.
/// It does not perform any password hashing itself, as this is typically handled
/// by a higher-level security service that:
///
/// 1. Retrieves the user and their salt using `get_user_by_email`
/// 2. Uses the salt to hash the provided password
/// 3. Calls this function with the properly hashed password
///
/// # Error Handling
///
/// For security reasons, this function provides a generic error message
/// regardless of whether the email wasn't found or the password was incorrect.
/// This prevents information leakage about existing email addresses.
pub async fn login_user(
    pool: &Pool<MySql>,
    email: &str,
    password: &str, // Should be pre-hashed
) -> anyhow::Result<User> {
    let user = sqlx::query_as::<_, User>("SELECT * FROM users WHERE email = ? AND password = ?")
        .bind(email)
        .bind(password)
        .fetch_one(pool)
        .await
        .context("Failed to login user")?;

    Ok(user)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/tables.rs:

use chrono::{DateTime, Utc};
use serde::{Deserialize, Serialize};

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct User {
    pub id: i64,
    pub name: String,
    pub salt: String,
    pub email: String,
    pub active: bool,
    pub password: String,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
    pub last_login_at: Option<DateTime<Utc>>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct App {
    pub id: i64,
    pub name: String,
    pub org_id: i64,
    pub git_repo: Option<String>,
    pub region_id: Option<i64>,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
    pub git_branch: Option<String>,
    pub maintenance_mode: bool,
    pub container_image_url: Option<String>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Org {
    pub id: i64,
    pub name: String,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Region {
    pub id: i64,
    pub name: String,
    pub provider: String, // enum in DB: 'kubernetes' or 'custom'
    pub status: String,   // enum in DB: 'active', 'maintenance', 'offline'
    pub created_at: DateTime<Utc>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Role {
    pub id: i64,
    pub name: String,
    pub created_at: DateTime<Utc>,
    pub description: Option<String>,
}

#[derive(Debug, sqlx::FromRow, Serialize, Deserialize)]
pub struct Permission {
    pub id: i64,
    pub name: String,
    pub created_at: DateTime<Utc>,
    pub description: Option<String>,
    pub resource_type: Option<String>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Build {
    pub id: i64,
    pub app_id: i64,
    pub source_version: Option<String>,
    pub commit_sha: Option<String>,
    pub commit_message: Option<String>,
    pub author: Option<String>,
    pub status: String, // enum: 'pending', 'building', 'succeeded', 'failed', 'canceled'
    pub build_pack_used: Option<String>,
    pub build_pack_url: Option<String>,
    pub build_pack_version: Option<String>,
    pub build_image: Option<String>,
    pub build_arguments: Option<serde_json::Value>,
    pub build_environment: Option<serde_json::Value>,
    pub build_cache_key: Option<String>,
    pub log_url: Option<String>,
    pub artifact_url: Option<String>,
    pub artifact_checksum: Option<String>,
    pub artifact_size: Option<i64>,
    pub error_message: Option<String>,
    pub started_at: Option<DateTime<Utc>>,
    pub completed_at: Option<DateTime<Utc>>,
    pub build_duration: Option<i32>, // in seconds
    pub created_at: DateTime<Utc>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Deployment {
    pub id: i64,
    pub status: String, // enum: 'pending', 'in_progress', 'deployed', 'failed'
    pub app_id: i64,
    pub build_id: i64,
    pub created_at: DateTime<Utc>,
    pub started_at: Option<DateTime<Utc>>,
    pub completed_at: Option<DateTime<Utc>>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Instance {
    pub id: i64,
    pub app_id: i64,
    pub instance_type: String,
    pub guid: String,
    pub status: String, // enum: 'running', 'starting', 'stopping', 'stopped', 'crashed', 'terminated', 'unknown'
    pub container_id: Option<String>,
    pub container_ip: Option<String>,
    pub allocation_id: Option<i64>,
    pub node_id: Option<i64>,
    pub instance_index: i32,
    pub last_health_check: Option<DateTime<Utc>>,
    pub health_status: String, // enum: 'healthy', 'unhealthy', 'unknown'
    pub cpu_usage: Option<f64>,
    pub memory_usage: Option<f64>,
    pub disk_usage: Option<f64>,
    pub uptime: Option<i32>,
    pub restart_count: Option<i32>,
    pub last_restart_reason: Option<String>,
    pub start_time: Option<DateTime<Utc>>,
    pub stop_time: Option<DateTime<Utc>>,
    pub exit_code: Option<i32>,
    pub exit_reason: Option<String>,
    pub scheduler_metadata: Option<serde_json::Value>,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}

#[derive(Debug, sqlx::FromRow, Serialize, Deserialize)]
pub struct AuditLog {
    pub id: i64,
    pub org_id: Option<i64>,
    pub action: String,
    pub user_id: Option<i64>,
    pub created_at: DateTime<Utc>,
    pub resource_id: Option<String>,
    pub resource_type: String,
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/leader.rs:

use std::sync::Arc;
use std::time::Duration;
use tokio::sync::RwLock;
use tokio::time;

use crate::state::SharedState;
use crate::CLUSTER_MANAGER;

/// Manages leader election in the OmniOrchestrator cluster.
///
/// The LeaderElection module is responsible for determining which node in the cluster
/// should act as the leader. It implements a simple deterministic leader election
/// algorithm based on node IDs to ensure that exactly one node assumes the leader role.
///
/// Leader election is a critical component in distributed systems that ensures:
/// - Coordination responsibilities are clearly assigned
/// - A single point of truth exists for cluster-wide decisions
/// - System stability is maintained through consistent leadership
///
/// The election process runs periodically to accommodate cluster changes such as
/// nodes joining or leaving the system.
pub struct LeaderElection {
    /// Unique identifier for the current node
    node_id: Arc<str>,

    /// Shared state that tracks leadership status and cluster information
    state: Arc<RwLock<SharedState>>,

    /// Timestamp of the last heartbeat received
    /// This can be used for more sophisticated leader election algorithms
    /// that take into account node responsiveness
    #[allow(unused)]
    last_heartbeat: Arc<RwLock<std::time::Instant>>,
}

impl LeaderElection {
    /// Creates a new LeaderElection instance.
    ///
    /// Initializes the leader election module with the current node's identity
    /// and a reference to the shared state. The last_heartbeat is initialized to
    /// the current time.
    ///
    /// # Arguments
    ///
    /// * `node_id` - Unique identifier for the current node
    /// * `state` - Shared state for tracking leadership status
    ///
    /// # Returns
    ///
    /// A new LeaderElection instance ready to begin the election process
    pub fn new(node_id: Arc<str>, state: Arc<RwLock<SharedState>>) -> Self {
        Self {
            node_id,
            state,
            last_heartbeat: Arc::new(RwLock::new(std::time::Instant::now())),
        }
    }

    /// Starts the leader election process.
    ///
    /// This method begins a continuous cycle of leader elections at a fixed interval.
    /// Once started, it will periodically execute the election_cycle method to
    /// determine the current leader based on the existing cluster composition.
    ///
    /// The election happens every 5 seconds, which provides a balance between
    /// responsiveness to cluster changes and system overhead.
    ///
    /// # Note
    ///
    /// This method runs indefinitely in a loop and should typically be
    /// spawned in its own task or thread.
    pub async fn start(&self) {
        // Create a timer that ticks every 5 seconds
        let mut interval = time::interval(Duration::from_secs(5));

        // Run the election cycle on each tick
        loop {
            interval.tick().await;
            self.election_cycle().await;
        }
    }

    /// Performs a single leader election cycle.
    ///
    /// This method implements the core leader election algorithm, which follows
    /// these steps:
    /// 1. Retrieve all nodes in the cluster
    /// 2. Sort the nodes by ID for deterministic selection
    /// 3. Select the first node in the sorted list as the leader
    /// 4. Update the shared state with the election results
    ///
    /// The algorithm is intentionally simple and deterministic, ensuring that all
    /// nodes will independently arrive at the same conclusion about who the leader is,
    /// without requiring additional communication.
    ///
    /// # Special Cases
    ///
    /// - If the cluster contains only one node, that node becomes the leader.
    /// - If the cluster contains no nodes (which shouldn't happen as the current node
    ///   should always be included), the current node becomes the leader by default.
    ///
    /// # Side Effects
    ///
    /// - Updates the shared state to reflect the new leader
    /// - Logs information about the election process and results
    async fn election_cycle(&self) {
        // Get reference to cluster manager and retrieve all nodes
        let cluster_manager = CLUSTER_MANAGER.read().await;
        let nodes = cluster_manager.get_nodes_and_self().await;

        // Log participating nodes for debugging
        log::info!("Nodes participating in election:");
        for node in &nodes {
            log::info!("  - {}", node.id);
        }

        // Acquire write lock on shared state to update leadership information
        let mut state = self.state.write().await;

        // Sort nodes by ID for deterministic leader selection
        // This ensures all nodes will independently choose the same leader
        let mut sorted_nodes = nodes.clone();
        sorted_nodes.sort_by(|a, b| a.id.cmp(&b.id));
        log::info!("Sorted nodes: {:?}", sorted_nodes);

        // Handle the case where this is the only node (or no nodes, which shouldn't happen)
        if sorted_nodes.is_empty() {
            state.is_leader = true;
            state.leader_id = Some(self.node_id.clone());
            log::info!("Single node {} becoming leader", self.node_id);
            return;
        }

        // First node in sorted list becomes leader
        let leader = &sorted_nodes[0];
        let is_self_leader = leader.id == self.node_id;
        log::info!("Leader logic: {} == {}", leader.id, self.node_id);

        // Update state with leader information
        state.is_leader = is_self_leader;
        state.leader_id = Some(leader.id.clone());

        // Log election results
        log::info!("Leader elected: {})", leader.id);
        log::info!(
            "This node ({}) is {}",
            self.node_id,
            if is_self_leader { "leader" } else { "follower" }
        );
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/logger.rs:

use std::fs::OpenOptions;
use std::io::{self, Write};
use std::sync::Arc;

use colored::Colorize;
use lazy_static::lazy_static;
use log::{Level, Log, Metadata, Record};
// use once_cell::sync::Lazy;
use parking_lot::Mutex;

lazy_static! {
    pub static ref LOGGER: DynamicLogger = DynamicLogger::new();
}

// A logger that dynamically switches between file and stdout
pub struct DynamicLogger {
    pub writer: Arc<Mutex<Box<dyn Write + Send>>>,
}

impl Default for DynamicLogger {
    fn default() -> Self {
        Self::new()
    }
}

impl DynamicLogger {
    pub fn new() -> Self {
        Self {
            writer: Arc::new(Mutex::new(Box::new(io::stdout()))),
        }
    }

    pub fn write_to_file(&self, file_path: &str) {
        let file = OpenOptions::new()
            .create(true)
            .append(true)
            .open(file_path)
            .expect("Failed to open log file");

        *self.writer.lock() = Box::new(file);
    }

    pub fn write_to_stdout(&self) {
        *self.writer.lock() = Box::new(io::stdout());
    }

    fn colorize_level(level: Level) -> colored::ColoredString {
        match level {
            Level::Error => "ERROR".red(),
            Level::Warn => "WARN".yellow(),
            Level::Info => "INFO".green(),
            Level::Debug => "DEBUG".blue(),
            Level::Trace => "TRACE".cyan(),
        }
    }
}

impl Log for DynamicLogger {
    fn enabled(&self, metadata: &Metadata) -> bool {
        let target = metadata.target();
        let is_relevant_target = target.starts_with("wgpu")
            || target.starts_with("winit")
            || target.starts_with(env!("CARGO_PKG_NAME")); // Current crate name

        is_relevant_target && metadata.level() <= Level::Debug
    }

    fn log(&self, record: &Record) {
        if self.enabled(record.metadata()) {
            let mut writer = self.writer.lock();
            let level = Self::colorize_level(record.level()); // Apply coloring
            writeln!(
                writer,
                "{} [{}] - {}",
                chrono::Local::now().format("%Y-%m-%d %H:%M:%S"),
                level,
                record.args()
            )
            .unwrap();
        }
    }

    fn flush(&self) {
        let mut writer = self.writer.lock();
        writer.flush().unwrap();
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/main.rs:

//-----------------------------------------------------------------------------
// OmniOrchestrator - A distributed system for managing and orchestrating
//-----------------------------------------------------------------------------
// Maintained by: Tristan J. Poland, Maxine Deandrade, Caznix, Haywood Spartian
// and the OmniCloud community.
//-----------------------------------------------------------------------------
// This is the entry point for the OmniOrchestrator server application.
// It is responsible of managing the entirity of the OmniCloud platform
// and its various components, including the database, API, and cluster
// management. It also handles bootstrapping when a new platform is created
// and provides a load balanced API for interacting with the platform's
// various components.
//-----------------------------------------------------------------------------

mod api;
mod cluster;
mod config;
mod db;
mod leader;
mod logger;
mod state;

// Import Third-party crates
use anyhow::anyhow;
use anyhow::Result;
use colored::Colorize;
use env_logger::{Builder, Target};
use lazy_static::lazy_static;
use reqwest::Client;
use rocket::Build;
use rocket::Rocket;
use serde::{Deserialize, Serialize};
use sqlx::mysql::MySqlPool;
use std::fs::File;
use std::io::Write;
use std::time::Duration;
use std::{env, sync::Arc};
use tokio::sync::RwLock;

// Import other pieces of modules for use
use crate::cluster::{ClusterManager, NodeInfo};
use crate::config::ServerConfig;
use crate::config::SERVER_CONFIG;
use crate::leader::LeaderElection;
use crate::state::SharedState;
use api::*; // We import this so we can mount the various routes for different API versions

#[macro_use]
extern crate rocket;

/// Extension trait for mounting multiple routes to a Rocket instance
trait RocketExt {
    /// Mount multiple route groups at once to simplify route registration
    ///
    /// # Arguments
    ///
    /// * `routes` - A vector of path and route pairs to mount
    fn mount_routes(self, routes: Vec<(&'static str, Vec<rocket::Route>)>) -> Self;
}

impl RocketExt for Rocket<Build> {
    fn mount_routes(self, routes: Vec<(&'static str, Vec<rocket::Route>)>) -> Self {
        let mut rocket = self;
        for (path, routes) in routes {
            println!("Mounting routes at {}", path);
            rocket = rocket.mount(path, routes);
        }
        rocket
    }
}

/// Global singleton instance of the cluster manager
/// Manages node discovery and peer connections
lazy_static! {
    static ref CLUSTER_MANAGER: Arc<RwLock<ClusterManager>> = {
        let state = format!("{}:{}", SERVER_CONFIG.address, SERVER_CONFIG.port);

        let bind1 = &state;
        let bind = bind1.clone();
        let state = SharedState::new(bind.into());
        let shared_state = Arc::new(RwLock::new(state));
        Arc::new(RwLock::new(ClusterManager::new(shared_state)))
    };
}

/// Message format for cluster status API responses
#[derive(Debug, Serialize, Deserialize)]
struct ClusterStatusMessage {
    /// Current role of the node (leader/follower)
    node_roles: String,
    /// List of nodes in the cluster
    cluster_nodes: Vec<NodeInfo>,
}

/// Standard API response format for cluster operations
#[derive(Serialize, Deserialize)]
struct ApiResponse {
    /// Status of the operation ("ok" or "error")
    status: String,
    /// Response message containing cluster information
    message: ClusterStatusMessage,
}

impl ClusterManager {
    /// Discovers and connects to peer nodes in the cluster
    ///
    /// # Arguments
    ///
    /// * `config` - Server configuration containing instance information
    /// * `my_port` - Current node's port to avoid self-connection
    ///
    /// # Returns
    ///
    /// Result indicating success or failure of the discovery process
    pub async fn discover_peers(&self, config: &ServerConfig, my_port: u16) -> Result<()> {
        let client = Client::new();

        for instance in &config.instances {
            let string = format!("{:#?}", instance);
            println!("discovered: {}", string.blue().bold());
            if instance.port == my_port {
                continue;
            }

            let node_address: Arc<str> = format!("{}:{}", instance.address, instance.port).into();
            let node_uri = format!("{}", node_address);

            match self.connect_to_peer(&client, &node_uri.clone()).await {
                Ok(_) => log::info!("Successfully connected to peer: {}", node_uri),
                Err(e) => {
                    log::warn!("Failed to connect to peer: {} {}", node_uri, e);
                    self.remove_node(node_uri.into()).await;
                }
            }
        }

        Ok(())
    }

    /// Attempts to establish a connection with a peer node
    ///
    /// # Arguments
    ///
    /// * `client` - HTTP client for making requests
    /// * `node_address` - Address of the peer node
    ///
    /// # Returns
    ///
    /// Result indicating success or failure of the connection attempt
    async fn connect_to_peer(&self, client: &Client, node_address: &str) -> Result<()> {
        let health_url = format!("http://{}/health", node_address);
        let response = client
            .get(&health_url)
            .timeout(Duration::from_secs(5))
            .send()
            .await?;

        if response.status().is_success() {
            let port = node_address
                .split(':')
                .next_back()
                .unwrap_or("80")
                .parse::<u16>()
                .unwrap_or(80);

            let node_info = NodeInfo {
                id: node_address.into(),
                address: node_address.into(),
                port,
            };

            self.register_node(node_info).await;
            Ok(())
        } else {
            Err(anyhow!("Node health check failed"))
        }
    }
}

/// Health check endpoint to verify node status
///
/// # Returns
///
/// JSON response with basic health status
#[get("/health")]
async fn health_check() -> rocket::serde::json::Json<ApiResponse> {
    rocket::serde::json::Json(ApiResponse {
        status: "ok".to_string(),
        message: ClusterStatusMessage {
            node_roles: "unknown".to_string(),
            cluster_nodes: vec![],
        },
    })
}

/// Cluster status endpoint providing detailed information about the cluster
///
/// # Arguments
///
/// * `state` - Shared state containing leadership information
/// * `cluster` - Cluster manager containing node information
///
/// # Returns
///
/// JSON response with cluster status details
#[get("/cluster/status")]
async fn cluster_status(
    state: &rocket::State<Arc<RwLock<SharedState>>>,
    cluster: &rocket::State<Arc<RwLock<ClusterManager>>>,
) -> rocket::serde::json::Json<ApiResponse> {
    let state = state.read().await;
    let nodes = cluster.read().await;

    let response = ApiResponse {
        status: "ok".to_string(),
        message: ClusterStatusMessage {
            node_roles: if state.is_leader {
                "leader".to_string()
            } else {
                "follower".to_string()
            },
            cluster_nodes: nodes.get_nodes().await,
        },
    };

    rocket::serde::json::Json(response)
}

/// Main entry point for the OmniOrchestrator server
///
/// Initializes the server components in the following order:
/// 1. Server configuration and logging
/// 2. Database connection
/// 3. Schema verification and optional migration
/// 4. Cluster management and peer discovery
/// 5. Leader election
/// 6. API route mounting and server start
#[rocket::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let port = SERVER_CONFIG.port;
    println!("Starting server on port {}", port);
    env::set_var("RUST_LOG", "trace");

    // Setup logging
    let file = File::create(format!("cluster-{}.log", port))?;
    Builder::new()
        .target(Target::Pipe(Box::new(file)))
        .filter_level(log::LevelFilter::Info)
        .format(|buf, record| {
            let style = buf.style();
            // Get default style
            let style = buf.default_level_style(record.level());
            writeln!(
                buf,
                "{}: {}",
                record.level(),
                style.value(format!("{}", record.args()))
            )
        })
        .init();

    // Initialize database pool
    println!("Connecting to database...");
    let database_url = env::var("DATABASE_URL")
        .unwrap_or_else(|_| "mysql://root:root@localhost:4001/omni".to_string());

    println!("Database URL: {}", database_url);
    println!("Initializing database connection pool...");
    let pool = MySqlPool::connect(&database_url)
        .await
        .expect("Failed to connect to MySQL database");

    // Initialize metadata system properly with mutex protection
    println!("Initializing metadata system...");
    db::v1::queries::metadata::initialize_metadata_system(&pool).await?;

    // Check database schema version and update if necessary
    let target_version = "1";
    let current_version = db::v1::queries::metadata::get_meta_value(&pool, "omni_schema_version")
        .await
        .unwrap_or_else(|_| "0".to_string());

    if current_version != target_version {
        println!("Current schema version: {}", current_version);
        println!("Target schema version: {}", target_version);
        println!("Type 'confirm' to update schema version:");

        let mut input = String::new();
        std::io::stdin().read_line(&mut input)?;

        if input.trim() == "confirm" {
            // Initialize database schema
            println!("Initializing database schema...");
            match db::init_schema(1, &pool).await {
                Ok(_) => {
                    println!("Database schema initialized");
                    db::v1::queries::metadata::set_meta_value(
                        &pool,
                        "omni_schema_version",
                        target_version,
                    )
                    .await
                    .expect("Failed to set meta value")
                }
                Err(e) => println!("Failed to initialize database schema: {:?}", e),
            };

            // Initialize sample data for the schema
            println!("initializing sample data...");
            match db::sample_data(&pool).await {
                Ok(_) => println!("Sample data initialized"),
                Err(e) => println!("Failed to initialize sample data: {:?}", e),
            };
        } else {
            println!("Schema update cancelled");
            return Ok(());
        }
    }

    // Initialize node state and cluster management
    let node_id: Arc<str> =
        format!("{}:{}", SERVER_CONFIG.address.clone(), SERVER_CONFIG.port).into();
    let shared_state: Arc<RwLock<SharedState>> =
        Arc::new(RwLock::new(SharedState::new(node_id.clone())));

    // Start peer discovery in background task
    tokio::task::spawn({
        let cluster_manager = CLUSTER_MANAGER.clone();
        let server_config = SERVER_CONFIG.clone();
        async move {
            loop {
                if let Err(e) = cluster_manager
                    .read()
                    .await
                    .discover_peers(&server_config, port)
                    .await
                {
                    log::error!("Failed to discover peers: {e}");
                }
                tokio::time::sleep(tokio::time::Duration::from_millis(2000)).await;
            }
        }
    });

    // Initialize and start leader election
    let leader_election = LeaderElection::new(node_id, shared_state.clone());

    // Define routes to mount
    let routes = vec![("/", routes![health_check]), ("/api/v1", api::v1::routes())];

    // Build, configure and launch the Rocket server
    let _rocket = rocket::build()
        .configure(rocket::Config {
            port,
            address: std::net::IpAddr::V4(std::net::Ipv4Addr::new(0, 0, 0, 0)),
            ..Default::default()
        })
        .manage(pool) // Add database pool to Rocket's state
        .manage(shared_state)
        .manage(CLUSTER_MANAGER.clone())
        .mount_routes(routes)
        .launch()
        .await?;
    Ok(())
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/state.rs:

use std::sync::Arc;

use serde::{Deserialize, Serialize};
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SharedState {
    pub node_id: Arc<str>,
    pub is_leader: bool,
    pub cluster_size: usize,
    pub leader_id: Option<Arc<str>>,
}

impl SharedState {
    pub fn new(node_id: Arc<str>) -> Self {
        Self {
            node_id,
            is_leader: false,
            cluster_size: 1,
            leader_id: None,
        }
    }
}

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
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/cluster.rs:

use colored::Colorize;
use log::debug;
use serde::{Deserialize, Serialize};
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::RwLock;

use crate::state::SharedState;

/// Represents a node in the OmniOrchestrator cluster.
///
/// This structure contains all the necessary information to identify and
/// communicate with a specific node in the distributed system. Each node
/// is uniquely identified by its ID, and contains network location information.
///
/// # Fields
///
/// * `id` - Unique identifier for the node, typically in the format of "address:port"
/// * `port` - The port number that the node is listening on
/// * `address` - The network address of the node for communication
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct NodeInfo {
    /// Unique identifier for the node in the cluster
    pub id: Arc<str>,
    /// Port number the node is listening on
    pub port: u16,
    /// Network address of the node
    pub address: Arc<str>,
}

/// Central manager for cluster operations and node tracking.
///
/// The ClusterManager is responsible for maintaining the state of the entire
/// cluster, including tracking which nodes are currently active, managing node
/// registration and removal, and providing information about the cluster's
/// current composition.
///
/// It uses thread-safe data structures to allow concurrent access from multiple
/// parts of the application, particularly important in a distributed system where
/// node changes can happen at any time.
///
/// # Fields
///
/// * `state` - Shared state that includes information about the current node and cluster
/// * `nodes` - Thread-safe map of all known nodes in the cluster, indexed by their address
#[derive(Debug)]
pub struct ClusterManager {
    /// Shared state containing information about the current node and overall cluster
    pub state: Arc<RwLock<SharedState>>,
    /// Thread-safe map of all nodes in the cluster, keyed by node address
    pub nodes: Arc<RwLock<HashMap<Arc<str>, NodeInfo>>>,
}

impl ClusterManager {
    /// Creates a new instance of the ClusterManager.
    ///
    /// Initializes a new cluster manager with the provided shared state and
    /// an empty nodes map. This is typically called during application startup
    /// to establish the cluster management subsystem.
    ///
    /// # Arguments
    ///
    /// * `state` - Shared state containing information about the current node
    ///
    /// # Returns
    ///
    /// A new ClusterManager instance ready to track and manage cluster nodes
    pub fn new(state: Arc<RwLock<SharedState>>) -> Self {
        Self {
            state,
            nodes: Arc::new(RwLock::new(HashMap::new())),
        }
    }

    /// Registers a new node in the cluster.
    ///
    /// This method adds a node to the cluster's node registry if it doesn't already exist.
    /// After registration, it updates the shared state with the new cluster size.
    /// The method uses colorized output to make debugging in the console easier.
    ///
    /// # Arguments
    ///
    /// * `node` - Information about the node to register
    ///
    /// # Side Effects
    ///
    /// * Updates the internal nodes map if the node is new
    /// * Updates the cluster size in the shared state
    /// * Prints diagnostic information to console
    pub async fn register_node(&self, node: NodeInfo) {
        let node_uid = node.address.clone();
        println!(
            "{}{}",
            "CALLED REGISTER NODE FUNCTION WITH PARAMS OF:"
                .white()
                .on_red()
                .bold(),
            node_uid.green()
        );

        // Check if the node already exists in our registry
        if self.nodes.read().await.contains_key(&node_uid) {
            println!("WE ALREADY HAD THIS NODE");
            return;
        }

        // Add the node to our registry and get the new size
        let size = {
            let mut nodes = self.nodes.write().await;
            println!(
                "{}{}",
                "ADDING NODE".white().on_red().bold().underline(),
                node_uid
            );
            nodes.insert(node_uid, node);
            let size = nodes.len();
            println!("Current node map: {:?}", nodes);
            size
        };

        // Update the cluster size in the shared state
        let mut state = self.state.write().await;
        state.cluster_size = size;
    }

    /// Removes a node from the cluster.
    ///
    /// This method removes a node from the cluster's node registry if it exists.
    /// After removal, it updates the shared state with the new cluster size.
    /// The method includes debug logging to track node removal operations.
    ///
    /// # Arguments
    ///
    /// * `node_uid` - Unique identifier of the node to remove, typically its address
    ///
    /// # Side Effects
    ///
    /// * Updates the internal nodes map by removing the specified node
    /// * Updates the cluster size in the shared state
    /// * Logs diagnostic information about the removal operation
    pub async fn remove_node(&self, node_uid: Arc<str>) {
        debug!(
            "{}{}",
            "CALING REMOVE NODE FUNCTION WITH PARAMS OF:"
                .white()
                .on_green()
                .bold(),
            node_uid.green()
        );

        // First check if the node exists in our registry
        {
            let nodes_read = self.nodes.read().await;
            if !nodes_read.contains_key(&node_uid) {
                log::info!("Attempted to remove a node that does not exist");
                log::info!("Current nodes: {:?}", nodes_read);
                return;
            }
        }

        // Remove the node from our registry
        let mut nodes = self.nodes.write().await;
        log::info!("Removing node: {}", node_uid.white().on_green().bold());
        nodes.remove(&node_uid);

        // Update the cluster size in the shared state
        let mut state = self.state.write().await;
        state.cluster_size = nodes.len();
    }

    /// Retrieves a list of all known nodes in the cluster.
    ///
    /// This method provides a snapshot of all the nodes currently registered
    /// in the cluster manager. It's useful for operations that need to iterate
    /// over all nodes or display cluster status information.
    ///
    /// # Returns
    ///
    /// A vector containing information about all known nodes in the cluster
    pub async fn get_nodes(&self) -> Vec<NodeInfo> {
        let nodes = self.nodes.read().await;
        nodes.values().cloned().collect()
    }

    /// Retrieves a list of all known nodes plus the current node.
    ///
    /// This method provides a complete view of the cluster including the current node.
    /// It's particularly useful for operations that need a complete picture of the cluster,
    /// such as leader election or quorum calculations.
    ///
    /// # Returns
    ///
    /// A vector containing information about all nodes in the cluster, including the current node
    ///
    /// # Side Effects
    ///
    /// * Prints diagnostic information about the current node and known nodes to console
    pub async fn get_nodes_and_self(&self) -> Vec<NodeInfo> {
        let state = self.state.read().await;
        let nodes = self.nodes.read().await;

        // Collect all known nodes into a vector
        let mut all_nodes: Vec<NodeInfo> = nodes.values().cloned().collect();

        // Add the current node to the collection
        all_nodes.push(NodeInfo {
            id: format!("{}", state.node_id).into(),
            address: state.node_id.split(':').next().unwrap_or_default().into(),
            port: state
                .node_id
                .split(':')
                .nth(1)
                .unwrap_or_default()
                .parse()
                .unwrap_or(0),
        });

        // Print diagnostic information
        println!("Current node ID: {}", state.node_id);
        println!("Known nodes: {:?}", nodes);

        all_nodes
    }

    /// Checks if a specific node is currently active in the cluster.
    ///
    /// This method determines if a node is still considered active within the cluster
    /// by checking if it exists in the nodes registry. It's useful for operations that
    /// need to verify a node's presence before attempting to communicate with it.
    ///
    /// # Arguments
    ///
    /// * `node_uid` - Unique identifier of the node to check, typically its address
    ///
    /// # Returns
    ///
    /// `true` if the node is active in the cluster, `false` otherwise
    pub async fn is_node_alive(&self, node_uid: Arc<str>) -> bool {
        let nodes = self.nodes.read().await;
        nodes.contains_key(&node_uid)
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/config/mod.rs:

use lazy_static::lazy_static;
use serde::{Deserialize, Serialize};
use std::sync::Arc;

/// Configuration for the OmniOrchestrator server application.
///
/// This structure defines all the configurable parameters for the server,
/// including network settings and behavior options. It supports serialization
/// to and deserialization from JSON for persistent configuration.
///
/// The configuration can be loaded from a file or generated with default
/// values if no configuration file exists.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ServerConfig {
    /// The port number on which the server will listen
    pub port: u16,

    /// The IP address to which the server will bind
    pub address: String,

    /// Whether to apply syntax highlighting to SQL logs
    pub highlight_sql: bool,

    /// List of other server instances in the cluster
    pub instances: Vec<Instance>,
}

/// Represents an instance of the server in the cluster.
///
/// This structure contains the network location information for a server
/// instance that is part of the OmniOrchestrator cluster. It's used for
/// peer discovery and communication between cluster nodes.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Instance {
    /// The port number on which the instance is listening
    pub port: u16,

    /// The hostname or IP address of the instance
    pub address: String,
}

/// Default implementation for ServerConfig.
///
/// Provides reasonable default values for a server configuration to be
/// used when no custom configuration is provided or when initializing
/// a new configuration file.
impl Default for ServerConfig {
    fn default() -> Self {
        Self {
            port: 8000,
            address: "127.0.0.1".to_string(),
            highlight_sql: true,
            instances: vec![Instance {
                port: 8000,
                address: "example.com".to_string(),
            }],
        }
    }
}

/// Possible errors that can occur during configuration operations.
///
/// This enum represents the various error conditions that might arise
/// when reading from or writing to the configuration file.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum ConfigError {
    /// Indicates that the configuration file could not be found
    FileNotFound,

    /// Indicates that writing to the configuration file failed
    FailedToWrite,

    /// Indicates that parsing the configuration file content failed
    ParseError,
}

/// Global static reference to the server configuration.
///
/// This lazy_static provides thread-safe access to the server configuration
/// throughout the application. It is initialized when first accessed,
/// reading from the configuration file or creating default settings if
/// no configuration exists.
///
/// # Panics
///
/// Panics if the configuration cannot be read or written, which would
/// prevent the server from starting properly.
lazy_static! {
    pub static ref SERVER_CONFIG: Arc<ServerConfig> =
        Arc::new(ServerConfig::read().expect("Failed to initalize server config"));
}

impl ServerConfig {
    /// Reads the server configuration from the config file.
    ///
    /// Attempts to load the configuration from "config.json" in the current
    /// directory. If the file doesn't exist or can't be read, it creates a new
    /// configuration file with default values and returns those defaults.
    ///
    /// # Returns
    ///
    /// * `Ok(ServerConfig)` - Successfully loaded or created configuration
    /// * `Err(ConfigError)` - Failed to parse existing configuration
    ///
    /// # Error Handling
    ///
    /// - If the file doesn't exist, creates a default configuration
    /// - If the file exists but can't be parsed, returns a ParseError
    pub fn read() -> Result<Self, ConfigError> {
        let config_path = "config.json";
        let config_content = match std::fs::read_to_string(config_path) {
            Ok(content) => content,
            Err(_) => {
                // If file doesn't exist, create a default configuration
                Self::write_default().expect("Failed to write default config");
                return Ok(ServerConfig::default());
            }
        };

        // Parse the configuration from JSON
        let config: ServerConfig = match serde_json::from_str(&config_content) {
            Ok(config) => config,
            Err(_) => return Err(ConfigError::ParseError),
        };

        Ok(config)
    }

    /// Writes the current configuration to the config file.
    ///
    /// Serializes the configuration to JSON and writes it to "config.json"
    /// in the current directory. This allows configuration changes to persist
    /// across server restarts.
    ///
    /// # Returns
    ///
    /// * `Ok(())` - Successfully wrote configuration to file
    /// * `Err(ConfigError)` - Failed to serialize or write configuration
    ///
    /// # Error Handling
    ///
    /// - Returns ParseError if serialization to JSON fails
    /// - Returns FailedToWrite if writing to the file fails
    pub fn write(&self) -> Result<(), ConfigError> {
        let config_path = "config.json";

        // Serialize the configuration to pretty-printed JSON
        let config_content = match serde_json::to_string_pretty(&self) {
            Ok(content) => content,
            Err(_) => return Err(ConfigError::ParseError),
        };

        // Write the JSON to the configuration file
        match std::fs::write(config_path, config_content) {
            Ok(_) => Ok(()),
            Err(_) => Err(ConfigError::FailedToWrite),
        }
    }

    /// Creates and writes a default configuration to the config file.
    ///
    /// This is a convenience method that creates a ServerConfig with default
    /// values and writes it to the configuration file. It's typically used
    /// when no configuration file exists yet.
    ///
    /// # Returns
    ///
    /// * `Ok(())` - Successfully wrote default configuration to file
    /// * `Err(ConfigError)` - Failed to write default configuration
    pub fn write_default() -> Result<(), ConfigError> {
        let config = ServerConfig::default();
        config.write()
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/mod.rs:

pub mod utils;
pub mod v1;

use sqlx::{Acquire, MySql};
use syntect::{
    easy::HighlightLines,
    highlighting::{Style, ThemeSet},
    parsing::SyntaxSet,
    util::{as_24_bit_terminal_escaped, LinesWithEndings},
};
use utils::split_sql_statements;
pub use v1::tables;

pub async fn init_schema(version: i64, pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> {
    println!("Initializing schema version {}", version);

    // Load base schema
    let mut statements = split_sql_statements(include_str!("../../sql/db_init.sql"));

    // Add all versions up to the requested schema version
    for v in 1..=version {
        let version_file = format!("./sql/versions/V{}/up.sql", v);
        if let Ok(sql) = std::fs::read_to_string(version_file.clone()) {
            println!("Stepping up to version {} using {}", v, version_file);
            statements.extend(split_sql_statements(&sql));
        }
    }

    // let ps = SyntaxSet::load_defaults_newlines();
    // let ts = ThemeSet::load_defaults();
    // let theme = &ts.themes["base16-ocean.dark"];
    // let new_theme = theme.clone();
    // new_theme.settings.background.unwrap().a = 1;
    // let syntax = ps.find_syntax_by_extension("sql").unwrap();
    // let mut h = HighlightLines::new(syntax, &new_theme);
    // let statements_str = statements.join("\n");
    // for line in LinesWithEndings::from(statements_str.as_str()) {
    //     let ranges: Vec<(Style, &str)> = h.highlight_line(line, &ps).unwrap();
    //     let escaped = as_24_bit_terminal_escaped(&ranges[..], true);
    //     print!("{}", escaped);
    // }

    // Execute each statement separately
    for statement in statements {
        if !statement.trim().is_empty() {
            println!("Executing statement: {}", statement);
            sqlx::query(&statement).execute(pool).await?;
        }
    }

    Ok(())
}

pub async fn sample_data(pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> {
    let mut conn = pool.acquire().await?;
    let trans = conn.begin().await?;
    let statements = split_sql_statements(include_str!("../../sql/sample_data.sql"));

    // Execute each statement separately
    for statement in statements {
        if !statement.trim().is_empty() {
            println!("Executing statement: {}", statement);
            sqlx::query(&statement).execute(pool).await?;
        }
    }

    Ok(())
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/utils.rs:

/// Split SQL into individual statements while handling edge cases
pub fn split_sql_statements(sql: &str) -> Vec<String> {
    let mut statements = Vec::new();
    let mut current_statement = String::new();
    let mut in_string = false;
    let mut in_comment = false;
    let mut delimiter = ';';

    for line in sql.lines() {
        let trimmed = line.trim();

        // Skip empty lines
        if trimmed.is_empty() {
            continue;
        }

        // Handle DELIMITER changes (common in MySQL scripts)
        if trimmed.to_uppercase().starts_with("DELIMITER") {
            if let Some(new_delimiter) = trimmed.chars().nth(9) {
                delimiter = new_delimiter;
                continue;
            }
        }

        // Handle comments
        if trimmed.starts_with("--") || trimmed.starts_with("#") {
            continue;
        }

        if trimmed.starts_with("/*") {
            in_comment = true;
            continue;
        }

        if trimmed.ends_with("*/") {
            in_comment = false;
            continue;
        }

        if in_comment {
            continue;
        }

        // Add the line to current statement
        current_statement.push_str(line);
        current_statement.push('\n');

        // Check for statement termination
        let mut chars: Vec<char> = line.chars().collect();
        while let Some(c) = chars.pop() {
            if c == '"' || c == '\'' {
                in_string = !in_string;
            } else if c == delimiter && !in_string {
                // We found a statement terminator
                if !current_statement.trim().is_empty() {
                    statements.push(current_statement.trim().to_string());
                    current_statement.clear();
                }
                break;
            }
        }
    }

    // Add the last statement if it doesn't end with a delimiter
    if !current_statement.trim().is_empty() {
        statements.push(current_statement.trim().to_string());
    }

    statements
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/mod.rs:

pub mod queries;
pub mod tables;
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/app.rs:

use super::super::tables::App;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Retrieves a paginated list of applications from the database.
///
/// This function fetches a subset of applications based on pagination parameters,
/// ordering them by their ID in ascending order. Pagination helps manage large
/// datasets by retrieving only a specific "page" of results.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `page` - Zero-based page number (e.g., 0 for first page, 1 for second page)
/// * `per_page` - Number of records to fetch per page
///
/// # Returns
///
/// * `Ok(Vec<App>)` - Successfully retrieved list of applications
/// * `Err(anyhow::Error)` - Failed to fetch applications, with context
///
/// # Examples
///
/// ```
/// let apps = list_apps(&pool, 0, 10).await?; // Get first 10 apps
/// ```
pub async fn list_apps(pool: &Pool<MySql>, page: i64, per_page: i64) -> anyhow::Result<Vec<App>> {
    println!("Attempting to fetch apps from database...");

    let result = sqlx::query_as::<_, App>("SELECT * FROM apps ORDER BY id ASC LIMIT ? OFFSET ?")
        .bind(per_page)
        .bind(page * per_page)
        .fetch_all(pool)
        .await;

    match result {
        Ok(apps) => {
            println!("Successfully fetched {} apps", apps.len());
            Ok(apps)
        }
        Err(e) => {
            eprintln!("Error fetching apps: {:#?}", e);
            Err(anyhow::Error::new(e).context("Failed to fetch apps"))
        }
    }
}

/// Retrieves a specific application by its unique identifier.
///
/// This function fetches a single application record matching the provided ID.
/// It's typically used for retrieving detailed information about a specific application.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the application to retrieve
///
/// # Returns
///
/// * `Ok(App)` - Successfully retrieved application
/// * `Err(anyhow::Error)` - Failed to fetch application (including if not found)
///
/// # Error Handling
///
/// Returns an error if no application with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_app_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<App> {
    let app = sqlx::query_as::<_, App>("SELECT * FROM apps WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch app")?;

    Ok(app)
}

/// Retrieves all applications belonging to a specific organization.
///
/// This function fetches all applications associated with the provided organization ID,
/// ordered by creation date in descending order (newest first). It's typically used
/// to display all applications owned by an organization.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `org_id` - Organization identifier to filter applications by
///
/// # Returns
///
/// * `Ok(Vec<App>)` - Successfully retrieved list of applications for the organization
/// * `Err(anyhow::Error)` - Failed to fetch applications
///
/// # Note
///
/// This function will return an empty vector if the organization exists but has no applications.
pub async fn get_apps_by_org(pool: &Pool<MySql>, org_id: i64) -> anyhow::Result<Vec<App>> {
    let apps =
        sqlx::query_as::<_, App>("SELECT * FROM apps WHERE org_id = ? ORDER BY created_at DESC")
            .bind(org_id)
            .fetch_all(pool)
            .await
            .context("Failed to fetch org apps")?;

    Ok(apps)
}

/// Creates a new application in the database.
///
/// This function inserts a new application record with the provided parameters.
/// It handles both required fields (name, organization ID) and optional fields.
/// The application is created with maintenance mode disabled by default.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `name` - Name of the application
/// * `org_id` - Organization ID that the application belongs to
/// * `git_repo` - Optional URL of the Git repository for the application
/// * `git_branch` - Optional branch name in the Git repository
/// * `container_image_url` - Optional URL for a container image
/// * `region_id` - Optional ID of the deployment region
///
/// # Returns
///
/// * `Ok(App)` - Successfully created application, including database-assigned fields
/// * `Err(anyhow::Error)` - Failed to create application
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn create_app(
    pool: &Pool<MySql>,
    name: &str,
    org_id: i64,
    git_repo: Option<&str>,
    git_branch: Option<&str>,
    container_image_url: Option<&str>,
    region_id: Option<i64>,
) -> anyhow::Result<App> {
    // Begin transaction
    let mut tx = pool.begin().await?;

    // Define query to insert app with default maintenance_mode set to false
    let app = sqlx::query_as::<_, App>(
        r#"INSERT INTO apps (
            name, org_id, git_repo, git_branch, container_image_url, region_id, maintenance_mode
        ) VALUES (?, ?, ?, ?, ?, ?, false)"#,
    )
    // Bind required parameters
    .bind(name)
    .bind(org_id)
    // Bind optional parameters
    .bind(git_repo)
    .bind(git_branch)
    .bind(container_image_url)
    .bind(region_id)
    // Execute query and handle errors
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create app")?;

    // Commit transaction
    tx.commit().await?;

    // Return newly created app
    Ok(app)
}

/// Updates an existing application in the database.
///
/// This function modifies an application record with the provided parameters.
/// It uses a dynamic SQL query that only updates fields for which values are provided,
/// leaving other fields unchanged. The updated_at timestamp is always updated
/// to reflect the modification time.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the application to update
/// * `name` - Optional new name for the application
/// * `git_repo` - Optional new Git repository URL
/// * `git_branch` - Optional new Git branch
/// * `container_image_url` - Optional new container image URL
/// * `region_id` - Optional new region ID
/// * `maintenance_mode` - Optional new maintenance mode status
///
/// # Returns
///
/// * `Ok(App)` - Successfully updated application with all current values
/// * `Err(anyhow::Error)` - Failed to update application
///
/// # Dynamic Query Building
///
/// The function dynamically constructs the UPDATE SQL statement based on which
/// parameters have values. This ensures the query only updates the fields that
/// need to change, improving efficiency and reducing the risk of unintended changes.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn update_app(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    git_repo: Option<&str>,
    git_branch: Option<&str>,
    container_image_url: Option<&str>,
    region_id: Option<i64>,
    maintenance_mode: Option<bool>,
) -> anyhow::Result<App> {
    // Define which fields are being updated
    let update_fields = [
        (name.is_some(), "name = ?"),
        (git_repo.is_some(), "git_repo = ?"),
        (git_branch.is_some(), "git_branch = ?"),
        (container_image_url.is_some(), "container_image_url = ?"),
        (region_id.is_some(), "region_id = ?"),
        (maintenance_mode.is_some(), "maintenance_mode = ?"),
    ];

    // Build update query with only the fields that have values
    let field_clauses = update_fields
        .iter()
        .filter(|(has_value, _)| *has_value)
        .map(|(_, field)| format!(", {}", field))
        .collect::<String>();

    let query = format!(
        "UPDATE apps SET updated_at = CURRENT_TIMESTAMP{} WHERE id = ?",
        field_clauses
    );

    // Start binding parameters
    let mut db_query = sqlx::query_as::<_, App>(&query);

    // Bind string parameters
    if let Some(val) = name {
        db_query = db_query.bind(val);
    }
    if let Some(val) = git_repo {
        db_query = db_query.bind(val);
    }
    if let Some(val) = git_branch {
        db_query = db_query.bind(val);
    }
    if let Some(val) = container_image_url {
        db_query = db_query.bind(val);
    }

    // Bind numeric/boolean parameters
    if let Some(val) = region_id {
        db_query = db_query.bind(val);
    }
    if let Some(val) = maintenance_mode {
        db_query = db_query.bind(val);
    }

    // Bind the ID parameter
    db_query = db_query.bind(id);

    // Execute the query in a transaction
    let mut tx = pool.begin().await?;
    let app = db_query
        .fetch_one(&mut *tx)
        .await
        .context("Failed to update app")?;

    tx.commit().await?;
    Ok(app)
}

/// Deletes an application from the database.
///
/// This function permanently removes an application record with the specified ID.
/// The operation is performed within a transaction to ensure data consistency.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the application to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the application
/// * `Err(anyhow::Error)` - Failed to delete the application
///
/// # Warning
///
/// This operation is irreversible. Once an application is deleted, all associated
/// data that depends on the application's existence may become invalid.
///
/// # Note
///
/// This function does not verify if the application exists before attempting deletion.
/// If the application does not exist, the operation will still succeed (as far as SQL is concerned),
/// but no rows will be affected.
pub async fn delete_app(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM apps WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete app")?;

    tx.commit().await?;
    Ok(())
}

/// Sets the maintenance mode status for an application.
///
/// This function updates only the maintenance_mode field of an application,
/// making it a more efficient alternative to update_app when only this field
/// needs to change. When an application is in maintenance mode, it typically
/// displays a maintenance page to users instead of normal operation.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the application to update
/// * `maintenance_mode` - Whether maintenance mode should be enabled (true) or disabled (false)
///
/// # Returns
///
/// * `Ok(App)` - Successfully updated application with the new maintenance mode status
/// * `Err(anyhow::Error)` - Failed to update maintenance mode
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn set_maintenance_mode(
    pool: &Pool<MySql>,
    id: i64,
    maintenance_mode: bool,
) -> anyhow::Result<App> {
    let mut tx = pool.begin().await?;

    let app = sqlx::query_as::<_, App>(
        "UPDATE apps SET maintenance_mode = ?, updated_at = CURRENT_TIMESTAMP WHERE id = ?",
    )
    .bind(maintenance_mode)
    .bind(id)
    .fetch_one(&mut *tx)
    .await
    .context(format!("Failed to update app {} maintenance mode", id))?;

    tx.commit().await?;
    Ok(app)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/audit_log.rs:

use super::super::tables::AuditLog;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Creates a new audit log entry in the system.
///
/// This function records an action performed within the system, tracking who
/// performed the action, what organization they belong to, what action was
/// performed, on what type of resource, and which specific resource was affected.
/// It serves as a critical component for maintaining accountability and tracking
/// system changes.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Optional ID of the user who performed the action (None for system actions)
/// * `org_id` - Optional ID of the organization in which the action occurred
/// * `action` - Description of the action performed (e.g., "create", "update", "delete")
/// * `resource_type` - Type of resource affected (e.g., "app", "deployment", "user")
/// * `resource_id` - Optional identifier of the specific resource affected
///
/// # Returns
///
/// * `Ok(AuditLog)` - Successfully created audit log entry with all database-assigned fields
/// * `Err(anyhow::Error)` - Failed to create the audit log entry
///
/// # Examples
///
/// ```
/// // Log a user creating an application
/// create_audit_log(
///     &pool,
///     Some(user_id),
///     Some(org_id),
///     "create",
///     "app",
///     Some(app_id.to_string())
/// ).await?;
///
/// // Log a system maintenance action
/// create_audit_log(
///     &pool,
///     None,
///     None,
///     "maintenance",
///     "system",
///     None
/// ).await?;
/// ```
pub async fn create_audit_log(
    pool: &Pool<MySql>,
    user_id: Option<i64>,
    org_id: Option<i64>,
    action: &str,
    resource_type: &str,
    resource_id: Option<String>,
) -> anyhow::Result<AuditLog> {
    let audit_log = sqlx::query_as::<_, AuditLog>(
        r#"
            INSERT INTO audit_logs (
            user_id, org_id, action, resource_type, resource_id
            ) VALUES (?, ?, ?, ?, ?)
        "#,
    )
    .bind(user_id)
    .bind(org_id)
    .bind(action)
    .bind(resource_type)
    .bind(resource_id)
    .fetch_one(pool)
    .await
    .context("Failed to create audit log")?;

    Ok(audit_log)
}

/// Retrieves a paginated list of audit logs ordered by creation time.
///
/// This function fetches audit logs with pagination support, allowing for
/// efficient browsing through potentially large numbers of log entries.
/// The most recent logs are returned first.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `limit` - Maximum number of logs to retrieve in this page
/// * `page` - Zero-based page offset (e.g., 0 for first page, 1 for second page)
///
/// # Returns
///
/// * `Ok(Vec<AuditLog>)` - Successfully retrieved audit logs for the requested page
/// * `Err(anyhow::Error)` - Failed to fetch the audit logs
///
/// # Pagination
///
/// The function calculates the appropriate OFFSET based on the page and limit values.
/// For example, with a limit of 10:
/// - page 0 → entries 0-9
/// - page 1 → entries 10-19
/// - page 2 → entries 20-29
///
/// # Notes
///
/// The page parameter in this function represents the page number, not the offset value.
/// The actual offset is calculated internally as `page * limit`.
pub async fn list_audit_logs_paginated(
    pool: &Pool<MySql>,
    limit: i64,
    page: i64,
) -> anyhow::Result<Vec<AuditLog>> {
    let audit_logs = sqlx::query_as::<_, AuditLog>(
        r#"
            SELECT * FROM audit_logs 
            ORDER BY created_at DESC 
            LIMIT ? OFFSET ?
        "#,
    )
    .bind(limit)
    .bind(page)
    .fetch_all(pool)
    .await
    .context("Failed to fetch audit logs")?;

    Ok(audit_logs)
}

/// Retrieves audit logs for a specific resource.
///
/// This function fetches audit logs related to a particular resource, identified
/// by its type and ID. This is useful for viewing the history of actions performed
/// on a specific entity in the system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `resource_type` - Type of resource to filter by (e.g., "app", "deployment")
/// * `resource_id` - Identifier of the specific resource to get logs for
/// * `limit` - Maximum number of logs to retrieve
///
/// # Returns
///
/// * `Ok(Vec<AuditLog>)` - Successfully retrieved audit logs for the resource
/// * `Err(anyhow::Error)` - Failed to fetch the resource audit logs
///
/// # Ordering
///
/// Results are ordered by creation time in descending order, so the most
/// recent actions appear first in the returned list.
///
/// # Example
///
/// ```
/// // Get the most recent 20 actions on an application
/// let app_history = get_audit_logs_by_resource(
///     &pool,
///     "app",
///     &app_id.to_string(),
///     20
/// ).await?;
/// ```
pub async fn get_audit_logs_by_resource(
    pool: &Pool<MySql>,
    resource_type: &str,
    resource_id: &str,
    limit: i64,
) -> anyhow::Result<Vec<AuditLog>> {
    let audit_logs = sqlx::query_as::<_, AuditLog>(
        r#"
            SELECT * FROM audit_logs 
            WHERE resource_type = ? AND resource_id = ?
            ORDER BY created_at DESC 
            LIMIT ?
        "#,
    )
    .bind(resource_type)
    .bind(resource_id)
    .bind(limit)
    .fetch_all(pool)
    .await
    .context("Failed to fetch resource audit logs")?;

    Ok(audit_logs)
}

/// Retrieves audit logs for actions performed by a specific user.
///
/// This function fetches audit logs for activities carried out by a particular user,
/// identified by their user ID. This is useful for monitoring user activities,
/// security auditing, or providing users with a history of their actions.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Unique identifier of the user whose logs to retrieve
/// * `limit` - Maximum number of logs to retrieve
///
/// # Returns
///
/// * `Ok(Vec<AuditLog>)` - Successfully retrieved audit logs for the user
/// * `Err(anyhow::Error)` - Failed to fetch the user audit logs
///
/// # Use Cases
///
/// Common use cases for this function include:
/// - Security monitoring for suspicious user activity
/// - User activity history displays in admin interfaces
/// - Accountability tracking for administrative actions
/// - Providing users with a history of their own actions in the system
///
/// # Ordering
///
/// Results are ordered by creation time in descending order, so the most
/// recent actions appear first in the returned list.
pub async fn get_user_audit_logs(
    pool: &Pool<MySql>,
    user_id: i64,
    limit: i64,
) -> anyhow::Result<Vec<AuditLog>> {
    let audit_logs = sqlx::query_as::<_, AuditLog>(
        r#"
            SELECT * FROM audit_logs 
            WHERE user_id = ?
            ORDER BY created_at DESC 
            LIMIT ?
        "#,
    )
    .bind(user_id)
    .bind(limit)
    .fetch_all(pool)
    .await
    .context("Failed to fetch user audit logs")?;

    Ok(audit_logs)
}

/// Retrieves audit logs for actions within a specific organization.
///
/// This function fetches audit logs for all activities that occurred within
/// a particular organization, identified by its organization ID. This is useful
/// for organizational-level auditing, compliance reporting, and activity monitoring.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `org_id` - Unique identifier of the organization whose logs to retrieve
/// * `limit` - Maximum number of logs to retrieve
///
/// # Returns
///
/// * `Ok(Vec<AuditLog>)` - Successfully retrieved audit logs for the organization
/// * `Err(anyhow::Error)` - Failed to fetch the organization audit logs
///
/// # Use Cases
///
/// Common use cases for this function include:
/// - Compliance reporting for organization activities
/// - Administrative oversight of organization-wide actions
/// - Organizational security auditing
/// - Activity dashboards for organization managers
///
/// # Ordering
///
/// Results are ordered by creation time in descending order, so the most
/// recent actions appear first in the returned list.
///
/// # Note
///
/// This function retrieves all actions associated with the organization,
/// regardless of which user performed them. This includes system actions
/// that affect the organization but weren't initiated by a specific user.
pub async fn get_org_audit_logs(
    pool: &Pool<MySql>,
    org_id: i64,
    limit: i64,
) -> anyhow::Result<Vec<AuditLog>> {
    let audit_logs = sqlx::query_as::<_, AuditLog>(
        r#"
            SELECT * FROM audit_logs 
            WHERE org_id = ?
            ORDER BY created_at DESC 
            LIMIT ?
        "#,
    )
    .bind(org_id)
    .bind(limit)
    .fetch_all(pool)
    .await
    .context("Failed to fetch organization audit logs")?;

    Ok(audit_logs)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/build.rs:

use super::super::tables::Build;
use anyhow::Context;
use sqlx::{FromRow, MySql, Pool};

/// Retrieves a paginated list of all builds in the system.
///
/// This function fetches builds with pagination support, ordering them by ID
/// in ascending order (oldest first). It provides a way to browse through
/// potentially large numbers of build records without loading them all at once.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `per_page` - Number of builds to return per page
/// * `page` - Zero-based page number (e.g., 0 for first page, 1 for second page)
///
/// # Returns
///
/// * `Ok(Vec<Build>)` - Successfully retrieved list of builds for the requested page
/// * `Err(anyhow::Error)` - Failed to fetch builds
///
/// # Pagination
///
/// The function calculates the appropriate OFFSET as `page * per_page`.
/// For example, with per_page = 10:
/// - page 0 → entries 0-9
/// - page 1 → entries 10-19
/// - page 2 → entries 20-29
pub async fn list_builds_paginated(
    pool: &Pool<MySql>,
    per_page: i64,
    page: i64,
) -> anyhow::Result<Vec<Build>> {
    let builds =
        sqlx::query_as::<_, Build>("SELECT * FROM builds ORDER BY id ASC LIMIT ? OFFSET ?")
            .bind(per_page)
            .bind(page)
            .fetch_all(pool)
            .await
            .context("Failed to fetch builds")?;

    Ok(builds)
}

/// Retrieves a paginated list of builds for a specific application.
///
/// This function fetches builds associated with a particular application,
/// with pagination support. Results are ordered by build ID in ascending order
/// (oldest first). This is useful for viewing the build history of a specific app.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose builds to retrieve
/// * `per_page` - Number of builds to return per page
/// * `offset` - Number of builds to skip (for pagination)
///
/// # Returns
///
/// * `Ok(Vec<Build>)` - Successfully retrieved list of builds for the application
/// * `Err(anyhow::Error)` - Failed to fetch builds
///
/// # Note
///
/// Unlike `list_builds_paginated`, this function uses a direct offset value
/// rather than calculating it from a page number. The caller must calculate
/// the appropriate offset based on their pagination scheme (typically `page * per_page`).
pub async fn list_builds_for_app_paginated(
    pool: &Pool<MySql>,
    app_id: i64,
    per_page: i64,
    offset: i64,
) -> anyhow::Result<Vec<Build>> {
    let builds = sqlx::query_as::<_, Build>(
        "SELECT * FROM builds WHERE app_id = ? ORDER BY id ASC LIMIT ? OFFSET ?",
    )
    .bind(app_id)
    .bind(per_page)
    .bind(offset)
    .fetch_all(pool)
    .await
    .context("Failed to fetch builds")?;

    Ok(builds)
}

/// Retrieves a specific build by its unique identifier.
///
/// This function fetches detailed information about a single build record.
/// It's typically used when specific build details are needed, such as
/// viewing build logs or checking build status.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to retrieve
///
/// # Returns
///
/// * `Ok(Build)` - Successfully retrieved build information
/// * `Err(anyhow::Error)` - Failed to fetch build (including if not found)
///
/// # Error Handling
///
/// Returns an error if no build with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_build_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Build> {
    let build = sqlx::query_as::<_, Build>("SELECT * FROM builds WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch build")?;

    Ok(build)
}

/// Creates a new build record in the database.
///
/// This function inserts a new build entry with the provided parameters.
/// It's typically called when a new build process is initiated for an application.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Identifier of the application this build belongs to
/// * `git_commit` - Git commit hash or identifier for this build
/// * `git_branch` - Git branch name used for this build
/// * `git_repo` - Git repository URL or identifier
/// * `status` - Initial status of the build (e.g., "pending", "in_progress")
/// * `build_log` - Initial build log content (may be empty or contain setup information)
///
/// # Returns
///
/// * `Ok(Vec<Build>)` - Successfully created build record(s)
/// * `Err(anyhow::Error)` - Failed to create build record
///
/// # Note
///
/// The function returns a vector of builds, which is unusual for a creation operation
/// that typically returns a single record. This may be due to specific implementation
/// requirements or to accommodate batch creation scenarios.
///
/// # Important
///
/// This function doesn't take a transaction parameter, so it commits changes
/// immediately. For operations that need to be part of a larger transaction,
/// consider enhancing this function to accept a transaction parameter.
pub async fn create_build(
    pool: &Pool<MySql>,
    app_id: i64,
    git_commit: &str,
    git_branch: &str,
    git_repo: &str,
    status: &str,
    build_log: &str,
) -> anyhow::Result<Vec<Build>> {
    let builds = sqlx::query_as::<_, Build>(
        "INSERT INTO builds (app_id, git_commit, git_branch, git_repo, status, build_log) VALUES (?, ?, ?, ?, ?, ?)"
    )
    .bind(app_id)
    .bind(git_commit)
    .bind(git_branch)
    .bind(git_repo)
    .bind(status)
    .bind(build_log)
    .fetch_all(pool)
    .await
    .context("Failed to update build")?;

    Ok(builds)
}

/// Updates an existing build record with new status and log information.
///
/// This function modifies a build record to reflect the current state of the
/// build process. It's typically called during or after a build process to
/// update its status and append to the build log.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to update
/// * `status` - New status of the build (e.g., "success", "failed", "in_progress")
/// * `build_log` - Updated build log content
///
/// # Returns
///
/// * `Ok(Build)` - Successfully updated build record
/// * `Err(anyhow::Error)` - Failed to update build
///
/// # Use Cases
///
/// Common use cases for this function include:
/// - Updating build status as it progresses through different stages
/// - Appending build output to the log as it becomes available
/// - Marking a build as complete with its final status
///
/// # Note
///
/// This function replaces the entire build log content rather than appending to it.
/// If incremental updates are needed, the caller should fetch the current log,
/// append to it, and then pass the complete updated log to this function.
pub async fn update_build(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    build_log: &str,
) -> anyhow::Result<Build> {
    let build =
        sqlx::query_as::<_, Build>("UPDATE builds SET status = ?, build_log = ? WHERE id = ?")
            .bind(status)
            .bind(build_log)
            .bind(id)
            .fetch_one(pool)
            .await
            .context("Failed to update build")?;

    Ok(build)
}

/// Deletes a specific build record from the database.
///
/// This function permanently removes a build record identified by its ID.
/// It's typically used for cleanup operations or when a build was created erroneously.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the build
/// * `Err(anyhow::Error)` - Failed to delete the build
///
/// # Warning
///
/// This operation is irreversible. Once a build is deleted, all associated
/// information including build logs and status history is permanently lost.
///
/// # Note
///
/// This function does not verify if the build exists before attempting deletion.
/// If the build does not exist, the operation will still succeed (as far as SQL is concerned),
/// but no rows will be affected.
pub async fn delete_build(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    sqlx::query("DELETE FROM builds WHERE id = ?")
        .bind(id)
        .execute(pool)
        .await
        .context("Failed to delete build")?;

    Ok(())
}

/// Deletes all build records associated with a specific application.
///
/// This function permanently removes all build records for a given application.
/// It's typically used when an application is being deleted, or when a complete
/// build history reset is desired.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose builds should be deleted
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the builds for the application
/// * `Err(anyhow::Error)` - Failed to delete the builds
///
/// # Warning
///
/// This operation is irreversible and bulk in nature. It will delete all build
/// records for the specified application without any additional confirmation.
/// Use with caution, especially in production environments.
///
/// # Use Cases
///
/// Common scenarios for using this function include:
/// - Application deletion (cleanup of associated data)
/// - Build history purging for storage optimization
/// - Resetting an application's build history before migration or major changes
///
/// # Note
///
/// If the application has no builds, this operation will succeed but affect zero rows.
pub async fn delete_builds_for_app(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<()> {
    sqlx::query("DELETE FROM builds WHERE app_id = ?")
        .bind(app_id)
        .execute(pool)
        .await
        .context("Failed to delete builds for app")?;

    Ok(())
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/deployment.rs:

use super::super::tables::{Build, Deployment};
use anyhow::Context;
use chrono::{DateTime, Utc};
use sqlx::{FromRow, MySql, Pool};

//=============================================================================
// Build Operations
//=============================================================================

/// Retrieves all builds for a specific application, ordered by creation time.
///
/// This function fetches the complete build history for an application, with
/// the most recent builds first. It's useful for displaying the build timeline
/// and history of an application.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose builds to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Build>)` - Successfully retrieved list of builds for the application
/// * `Err(anyhow::Error)` - Failed to fetch builds
///
/// # Note
///
/// This function returns all builds without pagination. For applications with
/// a large number of builds, consider using `get_app_builds` which supports
/// pagination.
pub async fn list_builds(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Build>> {
    let builds = sqlx::query_as::<_, Build>(
        "SELECT * FROM builds WHERE app_id = ? ORDER BY created_at DESC",
    )
    .bind(app_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch builds")?;

    Ok(builds)
}

/// Retrieves a specific build by its unique identifier.
///
/// This function fetches detailed information about a single build record.
/// It's typically used when detailed build information is needed, such as
/// for displaying build details or for triggering a deployment based on a build.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to retrieve
///
/// # Returns
///
/// * `Ok(Build)` - Successfully retrieved build information
/// * `Err(anyhow::Error)` - Failed to fetch build (including if not found)
///
/// # Error Handling
///
/// Returns an error if no build with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_build_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Build> {
    let build = sqlx::query_as::<_, Build>("SELECT * FROM builds WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch build")?;

    Ok(build)
}

/// Creates a new build record for an application.
///
/// This function initiates a build process by creating a build record in the database.
/// The build starts in a 'pending' status and can be updated as the build process progresses.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Identifier of the application this build belongs to
/// * `source_version` - Optional source version identifier (e.g., git commit hash or tag)
///
/// # Returns
///
/// * `Ok(Build)` - Successfully created build record
/// * `Err(anyhow::Error)` - Failed to create build record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn create_build(
    pool: &Pool<MySql>,
    app_id: i64,
    source_version: Option<&str>,
) -> anyhow::Result<Build> {
    let mut tx = pool.begin().await?;

    let build = sqlx::query_as::<_, Build>(
        "INSERT INTO builds (app_id, source_version, status) VALUES (?, ?, 'pending')",
    )
    .bind(app_id)
    .bind(source_version)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create build")?;

    tx.commit().await?;
    Ok(build)
}

/// Updates the status and timing information of an existing build.
///
/// This function modifies a build record to reflect its current state and progress.
/// It's typically called during the build lifecycle to update status from 'pending'
/// to 'in_progress' to 'succeeded' or 'failed', along with appropriate timestamps.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to update
/// * `status` - New status of the build (e.g., 'pending', 'in_progress', 'succeeded', 'failed')
/// * `started_at` - Optional timestamp when the build process started
/// * `completed_at` - Optional timestamp when the build process completed
///
/// # Returns
///
/// * `Ok(Build)` - Successfully updated build record
/// * `Err(anyhow::Error)` - Failed to update build
///
/// # Status Lifecycle
///
/// A typical build status lifecycle might be:
/// 1. 'pending' - Build is queued but not yet started
/// 2. 'in_progress' - Build process has begun (set started_at)
/// 3. 'succeeded' or 'failed' - Build has completed (set completed_at)
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn update_build_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    started_at: Option<DateTime<Utc>>,
    completed_at: Option<DateTime<Utc>>,
) -> anyhow::Result<Build> {
    let mut tx = pool.begin().await?;

    let build = sqlx::query_as::<_, Build>(
        r#"UPDATE builds 
        SET status = ?, started_at = ?, completed_at = ?
        WHERE id = ?"#,
    )
    .bind(status)
    .bind(started_at)
    .bind(completed_at)
    .bind(id)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to update build status")?;

    tx.commit().await?;
    Ok(build)
}

/// Retrieves the most recent successful build for an application.
///
/// This function finds the latest build with a 'succeeded' status for a given application.
/// It's commonly used for initiating deployments or for reporting the latest successful build.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application
///
/// # Returns
///
/// * `Ok(Build)` - Successfully retrieved the latest successful build
/// * `Err(anyhow::Error)` - Failed to fetch build or no successful build exists
///
/// # Error Handling
///
/// Returns an error if no successful builds exist for the application or
/// if a database error occurs during the query execution.
///
/// # Use Cases
///
/// Common use cases include:
/// - Determining what to deploy when a user requests "deploy latest build"
/// - Showing the latest valid build in the application dashboard
/// - Computing time since last successful build for metrics
pub async fn get_latest_successful_build(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Build> {
    let build = sqlx::query_as::<_, Build>(
        r#"SELECT * FROM builds 
        WHERE app_id = ? AND status = 'succeeded'
        ORDER BY created_at DESC LIMIT 1"#,
    )
    .bind(app_id)
    .fetch_one(pool)
    .await
    .context("Failed to fetch latest successful build")?;

    Ok(build)
}

/// Deletes a specific build from the database.
///
/// This function permanently removes a build record and should be used with caution.
/// It's typically used for cleanup operations or removing invalid builds.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the build
/// * `Err(anyhow::Error)` - Failed to delete the build
///
/// # Warning
///
/// This operation is irreversible. Consider the implications before deleting builds,
/// especially if they're referenced by deployments or other records.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_build(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM builds WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete build")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves a paginated list of builds for a specific application.
///
/// This function fetches builds associated with a particular application,
/// with pagination support. Results are ordered by creation time in descending order
/// (newest first).
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose builds to retrieve
/// * `limit` - Maximum number of builds to return
/// * `offset` - Number of builds to skip (for pagination)
///
/// # Returns
///
/// * `Ok(Vec<Build>)` - Successfully retrieved paginated list of builds
/// * `Err(anyhow::Error)` - Failed to fetch builds
///
/// # Pagination
///
/// The offset-based pagination works as follows:
/// - First page: offset=0, limit=N
/// - Second page: offset=N, limit=N
/// - Third page: offset=2*N, limit=N
///
/// # Use Cases
///
/// This function is preferred over `list_builds` when dealing with applications
/// that have a large number of builds, as it allows for efficient pagination.
pub async fn get_app_builds(
    pool: &Pool<MySql>,
    app_id: i64,
    limit: i64,
    offset: i64,
) -> anyhow::Result<Vec<Build>> {
    let builds = sqlx::query_as::<_, Build>(
        r#"SELECT * FROM builds 
        WHERE app_id = ?
        ORDER BY created_at DESC
        LIMIT ? OFFSET ?"#,
    )
    .bind(app_id)
    .bind(limit)
    .bind(offset)
    .fetch_all(pool)
    .await
    .context("Failed to fetch app builds")?;

    Ok(builds)
}

//=============================================================================
// Deployment Operations
//=============================================================================

/// Retrieves all deployments for a specific application, ordered by creation time.
///
/// This function fetches the complete deployment history for an application,
/// with the most recent deployments first. It's useful for displaying the
/// deployment timeline and history of an application.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose deployments to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Deployment>)` - Successfully retrieved list of deployments
/// * `Err(anyhow::Error)` - Failed to fetch deployments
///
/// # Note
///
/// This function returns all deployments without pagination. For applications with
/// a large number of deployments, consider using `get_app_deployments` which
/// supports pagination.
pub async fn list_deployments(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Deployment>> {
    let deployments = sqlx::query_as::<_, Deployment>(
        "SELECT * FROM deployments WHERE app_id = ? ORDER BY created_at DESC",
    )
    .bind(app_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch deployments")?;

    Ok(deployments)
}

/// Retrieves a specific deployment by its unique identifier.
///
/// This function fetches detailed information about a single deployment record.
/// It's typically used when detailed deployment information is needed, such as
/// for displaying deployment details or checking deployment status.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the deployment to retrieve
///
/// # Returns
///
/// * `Ok(Deployment)` - Successfully retrieved deployment information
/// * `Err(anyhow::Error)` - Failed to fetch deployment (including if not found)
///
/// # Error Handling
///
/// Returns an error if no deployment with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_deployment_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Deployment> {
    let deployment = sqlx::query_as::<_, Deployment>("SELECT * FROM deployments WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch deployment")?;

    Ok(deployment)
}

/// Creates a new deployment record for an application based on a specific build.
///
/// This function initiates a deployment process by creating a deployment record
/// in the database. The deployment starts in a 'pending' status and can be
/// updated as the deployment process progresses.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Identifier of the application this deployment belongs to
/// * `build_id` - Identifier of the build to deploy
///
/// # Returns
///
/// * `Ok(Deployment)` - Successfully created deployment record
/// * `Err(anyhow::Error)` - Failed to create deployment record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Relationships
///
/// Each deployment is associated with:
/// - An application (app_id)
/// - A specific build (build_id) that is being deployed
///
/// This allows tracking which version of the application is deployed and when.
pub async fn create_deployment(
    pool: &Pool<MySql>,
    app_id: i64,
    build_id: i64,
) -> anyhow::Result<Deployment> {
    let mut tx = pool.begin().await?;

    let deployment = sqlx::query_as::<_, Deployment>(
        "INSERT INTO deployments (app_id, build_id, status) VALUES (?, ?, 'pending')",
    )
    .bind(app_id)
    .bind(build_id)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create deployment")?;

    tx.commit().await?;
    Ok(deployment)
}

/// Updates the status and timing information of an existing deployment.
///
/// This function modifies a deployment record to reflect its current state and progress.
/// It's typically called during the deployment lifecycle to update status from 'pending'
/// to 'in_progress' to 'deployed' or 'failed', along with appropriate timestamps.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the deployment to update
/// * `status` - New status of the deployment (e.g., 'pending', 'in_progress', 'deployed', 'failed')
/// * `started_at` - Optional timestamp when the deployment process started
/// * `completed_at` - Optional timestamp when the deployment process completed
///
/// # Returns
///
/// * `Ok(Deployment)` - Successfully updated deployment record
/// * `Err(anyhow::Error)` - Failed to update deployment
///
/// # Status Lifecycle
///
/// A typical deployment status lifecycle might be:
/// 1. 'pending' - Deployment is queued but not yet started
/// 2. 'in_progress' - Deployment process has begun (set started_at)
/// 3. 'deployed' or 'failed' - Deployment has completed (set completed_at)
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn update_deployment_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    started_at: Option<DateTime<Utc>>,
    completed_at: Option<DateTime<Utc>>,
) -> anyhow::Result<Deployment> {
    let mut tx = pool.begin().await?;

    let deployment = sqlx::query_as::<_, Deployment>(
        r#"UPDATE deployments 
        SET status = ?, started_at = ?, completed_at = ?
        WHERE id = ?"#,
    )
    .bind(status)
    .bind(started_at)
    .bind(completed_at)
    .bind(id)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to update deployment status")?;

    tx.commit().await?;
    Ok(deployment)
}

/// Retrieves the most recent deployment for an application.
///
/// This function finds the latest deployment for a given application, regardless
/// of its status. It's commonly used for checking the current deployment status
/// or for display in application dashboards.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application
///
/// # Returns
///
/// * `Ok(Deployment)` - Successfully retrieved the latest deployment
/// * `Err(anyhow::Error)` - Failed to fetch deployment or no deployments exist
///
/// # Error Handling
///
/// Returns an error if no deployments exist for the application or
/// if a database error occurs during the query execution.
///
/// # Use Cases
///
/// Common use cases include:
/// - Showing the current deployment status in application dashboards
/// - Determining if a deployment is in progress
/// - Computing time since last deployment for metrics
pub async fn get_latest_deployment(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Deployment> {
    let deployment = sqlx::query_as::<_, Deployment>(
        r#"SELECT * FROM deployments 
        WHERE app_id = ? 
        ORDER BY created_at DESC 
        LIMIT 1"#,
    )
    .bind(app_id)
    .fetch_one(pool)
    .await
    .context("Failed to fetch latest deployment")?;

    Ok(deployment)
}

/// Retrieves successful deployments for a specific application.
///
/// This function fetches deployments with 'deployed' status for a given application,
/// limited to a specified number and ordered by creation time (newest first).
/// It's useful for displaying deployment history or for rollback operations.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application
/// * `limit` - Maximum number of successful deployments to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Deployment>)` - Successfully retrieved list of deployments
/// * `Err(anyhow::Error)` - Failed to fetch deployments
///
/// # Use Cases
///
/// Common use cases include:
/// - Providing a list of deployments that can be rolled back to
/// - Showing deployment history in application dashboards
/// - Tracking successful deployment frequency for metrics
pub async fn get_successful_deployments(
    pool: &Pool<MySql>,
    app_id: i64,
    limit: i64,
) -> anyhow::Result<Vec<Deployment>> {
    let deployments = sqlx::query_as::<_, Deployment>(
        r#"SELECT * FROM deployments 
        WHERE app_id = ? AND status = 'deployed'
        ORDER BY created_at DESC 
        LIMIT ?"#,
    )
    .bind(app_id)
    .bind(limit)
    .fetch_all(pool)
    .await
    .context("Failed to fetch successful deployments")?;

    Ok(deployments)
}

/// Deletes a specific deployment from the database.
///
/// This function permanently removes a deployment record and should be used with caution.
/// It's typically used for cleanup operations or removing invalid deployments.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the deployment to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the deployment
/// * `Err(anyhow::Error)` - Failed to delete the deployment
///
/// # Warning
///
/// This operation is irreversible. Consider the implications before deleting deployments,
/// especially for applications in production environments.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_deployment(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM deployments WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete deployment")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves a paginated list of deployments for a specific application.
///
/// This function fetches deployments associated with a particular application,
/// with pagination support. Results are ordered by creation time in descending order
/// (newest first).
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose deployments to retrieve
/// * `limit` - Maximum number of deployments to return
/// * `offset` - Number of deployments to skip (for pagination)
///
/// # Returns
///
/// * `Ok(Vec<Deployment>)` - Successfully retrieved paginated list of deployments
/// * `Err(anyhow::Error)` - Failed to fetch deployments
///
/// # Pagination
///
/// The offset-based pagination works as follows:
/// - First page: offset=0, limit=N
/// - Second page: offset=N, limit=N
/// - Third page: offset=2*N, limit=N
///
/// # Use Cases
///
/// This function is preferred over `list_deployments` when dealing with applications
/// that have a large number of deployments, as it allows for efficient pagination.
pub async fn get_app_deployments(
    pool: &Pool<MySql>,
    app_id: i64,
    limit: i64,
    offset: i64,
) -> anyhow::Result<Vec<Deployment>> {
    let deployments = sqlx::query_as::<_, Deployment>(
        r#"SELECT * FROM deployments 
        WHERE app_id = ?
        ORDER BY created_at DESC
        LIMIT ? OFFSET ?"#,
    )
    .bind(app_id)
    .bind(limit)
    .bind(offset)
    .fetch_all(pool)
    .await
    .context("Failed to fetch app deployments")?;

    Ok(deployments)
}

/// Retrieves a deployment with its associated build information.
///
/// This function fetches a deployment record together with the build it's
/// associated with, combining the data in a single query. This is more efficient
/// than making separate queries for deployment and build information.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `deployment_id` - Unique identifier of the deployment to retrieve
///
/// # Returns
///
/// * `Ok((Deployment, Build))` - Successfully retrieved deployment and build information
/// * `Err(anyhow::Error)` - Failed to fetch data (including if not found)
///
/// # Use Cases
///
/// Common use cases include:
/// - Displaying detailed deployment information including the build being deployed
/// - Getting complete information for logs or auditing
/// - Providing comprehensive information for deployment status pages
///
/// # Note
///
/// This function performs a JOIN operation to fetch both deployment and build data
/// in a single query, which is more efficient than making two separate database calls.
pub async fn get_deployment_with_build(
    pool: &Pool<MySql>,
    deployment_id: i64,
) -> anyhow::Result<(Deployment, Build)> {
    let row = sqlx::query(
        r#"SELECT d.*, b.* FROM deployments d
        JOIN builds b ON d.build_id = b.id
        WHERE d.id = ?"#,
    )
    .bind(deployment_id)
    .fetch_one(pool)
    .await
    .context("Failed to fetch deployment with build")?;

    let deployment = Deployment::from_row(&row)?;
    let build = Build::from_row(&row)?;

    Ok((deployment, build))
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/instance.rs:

use super::super::tables::Instance;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Retrieves all instances for a specific application.
///
/// This function fetches all instances associated with an application, ordered by
/// creation time with the most recent first. It provides a complete view of all
/// compute resources allocated to an application.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose instances to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Instance>)` - Successfully retrieved list of instances
/// * `Err(anyhow::Error)` - Failed to fetch instances
///
/// # Use Cases
///
/// Common use cases include:
/// - Displaying all instances in an application dashboard
/// - Monitoring resource usage across an application
/// - Auditing instance allocation and lifecycle
pub async fn list_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Instance>> {
    let instances = sqlx::query_as::<_, Instance>(
        "SELECT * FROM instances WHERE app_id = ? ORDER BY created_at DESC",
    )
    .bind(app_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch instances")?;

    Ok(instances)
}

/// Retrieves a specific instance by its unique identifier.
///
/// This function fetches detailed information about a single compute instance.
/// It's typically used when specific instance details are needed, such as
/// for status monitoring or management operations.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the instance to retrieve
///
/// # Returns
///
/// * `Ok(Instance)` - Successfully retrieved instance information
/// * `Err(anyhow::Error)` - Failed to fetch instance (including if not found)
///
/// # Error Handling
///
/// Returns an error if no instance with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_instance_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Instance> {
    let instance = sqlx::query_as::<_, Instance>("SELECT * FROM instances WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch instance")?;

    Ok(instance)
}

/// Creates a new compute instance for an application.
///
/// This function provisions a new compute instance for an application with the
/// specified instance type. The instance is initially created with a 'provisioning'
/// status and 'running' instance_status.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Identifier of the application this instance belongs to
/// * `instance_type` - Type of instance to create (e.g., 'small', 'medium', 'large')
///
/// # Returns
///
/// * `Ok(Instance)` - Successfully created instance record
/// * `Err(anyhow::Error)` - Failed to create instance record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # State Model
///
/// The instance is created with:
/// - `status`: 'provisioning' - Indicates the instance is being set up
/// - `instance_status`: 'running' - Indicates the intended operational state
///
/// These states will be updated as the instance progresses through its lifecycle.
pub async fn create_instance(
    pool: &Pool<MySql>,
    app_id: i64,
    instance_type: &str,
) -> anyhow::Result<Instance> {
    let mut tx = pool.begin().await?;

    let instance = sqlx::query_as::<_, Instance>(
        r#"INSERT INTO instances (
            app_id, instance_type, status, instance_status
        ) VALUES (?, ?, 'provisioning', 'running')"#,
    )
    .bind(app_id)
    .bind(instance_type)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create instance")?;

    tx.commit().await?;
    Ok(instance)
}

/// Updates the status and details of an existing instance.
///
/// This function modifies an instance record to reflect its current state and
/// associated runtime information. It's typically called during the instance
/// lifecycle as it changes state or is assigned to specific infrastructure.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the instance to update
/// * `status` - New provisioning status (e.g., 'provisioning', 'running', 'failed')
/// * `instance_status` - New operational status (e.g., 'running', 'stopped', 'terminated')
/// * `container_id` - Optional identifier of the container running the instance
/// * `node_name` - Optional name of the node hosting the instance
///
/// # Returns
///
/// * `Ok(Instance)` - Successfully updated instance record
/// * `Err(anyhow::Error)` - Failed to update instance
///
/// # Status Model
///
/// The instance has two status fields:
/// - `status`: Represents the provisioning lifecycle (provisioning, running, failed)
/// - `instance_status`: Represents the operational state (running, stopped, terminated)
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn update_instance_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    instance_status: &str,
    container_id: Option<&str>,
    node_name: Option<&str>,
) -> anyhow::Result<Instance> {
    let mut tx = pool.begin().await?;

    let instance = sqlx::query_as::<_, Instance>(
        r#"UPDATE instances 
        SET status = ?, instance_status = ?, container_id = ?, node_name = ?, 
            updated_at = CURRENT_TIMESTAMP 
        WHERE id = ?"#,
    )
    .bind(status)
    .bind(instance_status)
    .bind(container_id)
    .bind(node_name)
    .bind(id)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to update instance status")?;

    tx.commit().await?;
    Ok(instance)
}

/// Deletes a specific instance from the database.
///
/// This function permanently removes an instance record from the database.
/// It's typically used for cleanup operations after an instance has been
/// terminated, or to remove invalid instances.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the instance to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the instance
/// * `Err(anyhow::Error)` - Failed to delete the instance
///
/// # Warning
///
/// This operation is irreversible and should generally only be performed after
/// ensuring that the actual compute resource has been properly terminated.
/// Otherwise, resource leaks may occur.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_instance(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM instances WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete instance")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves all running instances for a specific application.
///
/// This function fetches all instances in the 'running' state for an application,
/// ordered by creation time with the most recent first. It's useful for monitoring
/// active compute resources and managing application scaling.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose running instances to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Instance>)` - Successfully retrieved list of running instances
/// * `Err(anyhow::Error)` - Failed to fetch running instances
///
/// # Use Cases
///
/// Common use cases include:
/// - Monitoring active compute resources
/// - Load balancing traffic across running instances
/// - Determining if auto-scaling is necessary
/// - Checking application health through instance distribution
pub async fn get_running_instances(
    pool: &Pool<MySql>,
    app_id: i64,
) -> anyhow::Result<Vec<Instance>> {
    let instances = sqlx::query_as::<_, Instance>(
        r#"SELECT * FROM instances 
        WHERE app_id = ? AND instance_status = 'running'
        ORDER BY created_at DESC"#,
    )
    .bind(app_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch running instances")?;

    Ok(instances)
}

/// Counts the number of running instances for a specific application.
///
/// This function returns the total count of instances in the 'running' state
/// for an application. It's more efficient than fetching all instances and
/// counting them, especially when only the count is needed.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application
///
/// # Returns
///
/// * `Ok(i64)` - Successfully retrieved count of running instances
/// * `Err(anyhow::Error)` - Failed to count running instances
///
/// # Use Cases
///
/// Common use cases include:
/// - Auto-scaling decisions based on current instance count
/// - Monitoring application capacity
/// - Enforcing instance limits based on account tier
/// - Billing calculations based on active instance time
pub async fn count_running_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<i64> {
    let count = sqlx::query_scalar::<_, i64>(
        r#"SELECT COUNT(*) FROM instances 
        WHERE app_id = ? AND instance_status = 'running'"#,
    )
    .bind(app_id)
    .fetch_one(pool)
    .await
    .context("Failed to count running instances")?;

    Ok(count)
}

/// Terminates all running instances for a specific application.
///
/// This function marks all running instances of an application as 'terminated'.
/// It's typically used during application shutdown, maintenance, or redeployment
/// scenarios when all compute resources need to be released.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose instances to terminate
///
/// # Returns
///
/// * `Ok(())` - Successfully marked instances as terminated
/// * `Err(anyhow::Error)` - Failed to terminate instances
///
/// # Important
///
/// This function only updates the database records to reflect termination.
/// The actual termination of compute resources should be handled by a separate
/// process that reacts to these status changes.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Use Cases
///
/// Common scenarios for using this function include:
/// - Application shutdown or decommissioning
/// - Emergency resource release during cost overruns
/// - Preparing for maintenance or major version upgrades
/// - Responding to security incidents requiring isolation
pub async fn terminate_all_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query(
        r#"UPDATE instances 
        SET status = 'terminated', 
            instance_status = 'terminated',
            updated_at = CURRENT_TIMESTAMP 
        WHERE app_id = ? AND instance_status = 'running'"#,
    )
    .bind(app_id)
    .execute(&mut *tx)
    .await
    .context("Failed to terminate instances")?;

    tx.commit().await?;
    Ok(())
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/metadata.rs:

use anyhow::{Context, Result};
use lazy_static::lazy_static;
use sqlx::{MySql, Pool};
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::Mutex;

/// Global mutex for synchronizing metadata operations.
///
/// This mutex prevents race conditions when multiple threads attempt to modify
/// the metadata table simultaneously. It's particularly important for operations
/// like table creation and key deduplication which require exclusive access.
lazy_static! {
    static ref METADATA_MUTEX: Mutex<()> = Mutex::new(());
}

/// Creates the metadata table in the database if it doesn't already exist.
///
/// This function ensures that the system has a place to store key-value metadata.
/// It uses a mutex to prevent multiple threads from attempting to create the table
/// simultaneously, and includes schema optimizations like indices and uniqueness constraints.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(())` - Table was successfully created or already existed
/// * `Err(anyhow::Error)` - Failed to create the table
///
/// # Concurrency
///
/// This function acquires the global metadata mutex to ensure thread safety.
/// If the table already exists, it returns immediately without performing any changes.
///
/// # Schema
///
/// The metadata table is created with the following schema:
/// - `id`: Auto-incrementing primary key
/// - `key`: Unique string identifier (indexed for fast lookups)
/// - `value`: Text field storing the metadata value
/// - `created_at`: Timestamp of when the record was created
/// - `updated_at`: Timestamp of the last update to the record
pub async fn create_meta_table(pool: &Pool<MySql>) -> Result<()> {
    // Acquire a lock to ensure only one thread can modify the metadata table at a time
    let _lock = METADATA_MUTEX.lock().await;

    // First check if table exists to prevent unnecessary queries
    if meta_table_exists_internal(pool).await? {
        return Ok(());
    }

    // Use stronger uniqueness enforcement in schema
    let result = sqlx::query(
        r#"
        CREATE TABLE IF NOT EXISTS metadata (
            id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
            `key` VARCHAR(255) NOT NULL,
            value TEXT NOT NULL,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
            updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
            UNIQUE KEY unique_key (`key`),
            INDEX idx_metadata_key (`key`)
        ) ENGINE=InnoDB
        "#,
    )
    .execute(pool)
    .await
    .context("Error creating metadata table")?;

    log::info!("Successfully created metadata table");

    // After creating the table, ensure no duplicates exist
    cleanup_duplicate_keys_internal(pool).await?;

    Ok(())
}

/// Retrieves a metadata value by its key.
///
/// This function performs a simple lookup in the metadata table to retrieve
/// the value associated with the provided key.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `key` - The unique key whose value to retrieve
///
/// # Returns
///
/// * `Ok(String)` - Successfully retrieved the value for the key
/// * `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist
///
/// # Error Handling
///
/// Returns an error if the key doesn't exist in the metadata table or if a database
/// error occurs during the query execution.
///
/// # Concurrency
///
/// This function doesn't acquire the metadata mutex since it only performs a read
/// operation, which doesn't risk data corruption.
pub async fn get_meta_value(pool: &Pool<MySql>, key: &str) -> Result<String> {
    // No need for mutex here since we're only reading
    let value = sqlx::query_scalar::<_, String>("SELECT value FROM metadata WHERE `key` = ?")
        .bind(key)
        .fetch_one(pool)
        .await
        .context(format!("Failed to fetch metadata value for key '{}'", key))?;

    Ok(value)
}

/// Sets a metadata value for a specific key.
///
/// This function stores a key-value pair in the metadata table. If the key already
/// exists, its value is updated. The operation is performed atomically within a
/// transaction and is protected by a mutex to prevent concurrent modifications.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `key` - The unique key to associate with the value
/// * `value` - The value to store
///
/// # Returns
///
/// * `Ok(())` - Successfully stored the key-value pair
/// * `Err(anyhow::Error)` - Failed to store the key-value pair
///
/// # Concurrency
///
/// This function acquires the global metadata mutex to ensure thread safety
/// when multiple threads attempt to modify the same key.
///
/// # Transaction Handling
///
/// This function uses a database transaction that:
/// 1. Deletes any existing entries with the same key
/// 2. Inserts the new key-value pair
///
/// If any part of this operation fails, the entire transaction is rolled back,
/// preserving data consistency.
pub async fn set_meta_value(pool: &Pool<MySql>, key: &str, value: &str) -> Result<()> {
    // Acquire a lock to ensure only one thread can modify a key at a time
    let _lock = METADATA_MUTEX.lock().await;

    // Use a transaction to ensure atomicity
    let mut tx = pool.begin().await.context("Failed to begin transaction")?;

    // First delete any existing entries with this key to ensure no duplicates
    sqlx::query("DELETE FROM metadata WHERE `key` = ?")
        .bind(key)
        .execute(&mut *tx)
        .await
        .context(format!(
            "Failed to delete existing metadata entry for key '{}'",
            key
        ))?;

    // Then insert the new value
    sqlx::query("INSERT INTO metadata (`key`, value) VALUES (?, ?)")
        .bind(key)
        .bind(value)
        .execute(&mut *tx)
        .await
        .context(format!("Failed to insert metadata value for key '{}'", key))?;

    // Commit the transaction
    tx.commit().await.context("Failed to commit transaction")?;

    Ok(())
}

/// Internal function to check if the metadata table exists.
///
/// This function checks if the metadata table exists in the current database
/// without acquiring the metadata mutex. It's intended for internal use by
/// functions that already hold the mutex.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(bool)` - True if the table exists, false otherwise
/// * `Err(anyhow::Error)` - Failed to check if the table exists
///
/// # Note
///
/// This is an internal function not protected by the metadata mutex.
/// It should only be called from functions that already hold the mutex
/// or where concurrent access is not a concern.
async fn meta_table_exists_internal(pool: &Pool<MySql>) -> Result<bool> {
    let table_exists = sqlx::query_scalar::<_, i64>(
        "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema = DATABASE() AND table_name = 'metadata'"
    )
    .fetch_one(pool)
    .await
    .context("Failed to check if metadata table exists")?;

    Ok(table_exists > 0)
}

/// Checks if the metadata table exists in the database.
///
/// This function provides a thread-safe way to check if the metadata table
/// has been created in the database.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(bool)` - True if the table exists, false otherwise
/// * `Err(anyhow::Error)` - Failed to check if the table exists
///
/// # Concurrency
///
/// This function doesn't acquire the metadata mutex since it only performs a read
/// operation, which doesn't risk data corruption.
pub async fn meta_table_exists(pool: &Pool<MySql>) -> Result<bool> {
    // No need for mutex here since we're only reading
    meta_table_exists_internal(pool).await
}

/// Internal function to clean up duplicate metadata keys.
///
/// This function identifies and resolves duplicate keys in the metadata table
/// by keeping only the most recently updated entry for each key. It's intended
/// for internal use by functions that already hold the metadata mutex.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(usize)` - Number of duplicate entries that were removed
/// * `Err(anyhow::Error)` - Failed to clean up duplicate keys
///
/// # Process
///
/// For each key with multiple entries, this function:
/// 1. Identifies the most recently updated entry by `updated_at` timestamp
/// 2. Deletes all other entries with the same key
/// 3. Logs a warning if duplicates were found
///
/// # Note
///
/// This is an internal function not protected by the metadata mutex.
/// It should only be called from functions that already hold the mutex.
async fn cleanup_duplicate_keys_internal(pool: &Pool<MySql>) -> Result<usize> {
    // Find duplicate keys
    let duplicates = sqlx::query_as::<_, (String,)>(
        r#"
        SELECT `key` FROM metadata 
        GROUP BY `key` 
        HAVING COUNT(*) > 1
        "#,
    )
    .fetch_all(pool)
    .await
    .context("Failed to fetch duplicate keys")?;

    let mut cleaned_count = 0;

    // For each duplicate key, keep only the latest entry
    for (key,) in duplicates {
        let mut tx = pool.begin().await?;

        // Get the ID of the most recently updated entry
        let latest_id = sqlx::query_scalar::<_, i64>(
            "SELECT id FROM metadata WHERE `key` = ? ORDER BY updated_at DESC LIMIT 1",
        )
        .bind(&key)
        .fetch_one(&mut *tx)
        .await
        .context(format!("Failed to get latest entry ID for key '{}'", key))?;

        // Delete all entries with this key except the latest one
        let deleted = sqlx::query("DELETE FROM metadata WHERE `key` = ? AND id != ?")
            .bind(&key)
            .bind(latest_id)
            .execute(&mut *tx)
            .await
            .context(format!(
                "Failed to delete duplicate entries for key '{}'",
                key
            ))?;

        cleaned_count += deleted.rows_affected() as usize;

        tx.commit().await.context("Failed to commit transaction")?;

        if cleaned_count > 0 {
            log::warn!(
                "Cleaned up {} duplicate entries for key '{}'",
                cleaned_count,
                key
            );
        }
    }

    Ok(cleaned_count)
}

/// Cleans up duplicate metadata keys in a thread-safe manner.
///
/// This function provides a public, mutex-protected interface to clean up
/// duplicate keys in the metadata table. It ensures that only one thread
/// can perform this operation at a time.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(usize)` - Number of duplicate entries that were removed
/// * `Err(anyhow::Error)` - Failed to clean up duplicate keys
///
/// # Concurrency
///
/// This function acquires the global metadata mutex to ensure thread safety
/// when cleaning up duplicate keys.
///
/// # Use Cases
///
/// This function is useful for:
/// - Periodic maintenance of the metadata table
/// - Resolving inconsistencies that might have been introduced by bugs
/// - Cleaning up after schema migrations or application upgrades
pub async fn cleanup_duplicate_keys(pool: &Pool<MySql>) -> Result<usize> {
    let _lock = METADATA_MUTEX.lock().await;
    cleanup_duplicate_keys_internal(pool).await
}

/// Initializes the metadata system, ensuring the table exists and is clean.
///
/// This function provides a safe way to initialize the metadata system by:
/// 1. Creating the metadata table if it doesn't exist
/// 2. Cleaning up any duplicate keys that might exist
///
/// It's designed to be called during application startup to ensure the metadata
/// system is in a consistent state before it's used.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(())` - Successfully initialized the metadata system
/// * `Err(anyhow::Error)` - Failed to initialize the metadata system
///
/// # Concurrency
///
/// This function acquires the global metadata mutex to ensure thread safety
/// during initialization.
///
/// # Warning
///
/// If duplicate keys are found and cleaned up during initialization, an error
/// is logged as this could indicate issues with the application's use of the
/// metadata API.
pub async fn initialize_metadata_system(pool: &Pool<MySql>) -> Result<()> {
    let _lock = METADATA_MUTEX.lock().await;

    // Create table if it doesn't exist
    if !meta_table_exists_internal(pool).await? {
        // Use direct query execution to create table
        sqlx::query(
            r#"
            CREATE TABLE IF NOT EXISTS metadata (
                id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
                `key` VARCHAR(255) NOT NULL,
                value TEXT NOT NULL,
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
                UNIQUE KEY unique_key (`key`),
                INDEX idx_metadata_key (`key`)
            ) ENGINE=InnoDB
            "#,
        )
        .execute(pool)
        .await
        .context("Error creating metadata table")?;

        log::info!("Successfully created metadata table");
    }

    // Always clean up any duplicates that may exist
    let cleaned = cleanup_duplicate_keys_internal(pool).await?;
    if cleaned > 0 {
        log::error!("Cleaned up {} total duplicate metadata entries during initialization, this could indicate issues with your usage of the matadata API", cleaned);
    }

    Ok(())
}

/// Cache implementation for metadata to reduce database access.
///
/// This cache maintains an in-memory copy of metadata values to minimize
/// database queries. It provides methods to get and set values, as well as
/// to refresh the entire cache from the database.
///
/// # Fields
///
/// * `pool` - Database connection pool for executing queries
/// * `cache` - In-memory hash map storing key-value pairs
///
/// # Thread Safety
///
/// This struct is not thread-safe on its own and should either be used from a
/// single thread or wrapped in a synchronization primitive like `Arc<Mutex<MetadataCache>>`.
///
/// # Performance Considerations
///
/// The cache can significantly reduce database load for frequently accessed
/// metadata values, but it can become stale if other processes modify the
/// metadata table directly. Use `refresh_cache` periodically or after expected
/// external changes.
pub struct MetadataCache {
    /// Database connection pool for executing queries
    pool: Pool<MySql>,
    /// In-memory cache of metadata key-value pairs
    cache: HashMap<String, String>,
}

impl MetadataCache {
    /// Creates a new metadata cache with an empty cache and the provided database pool.
    ///
    /// # Arguments
    ///
    /// * `pool` - Database connection pool for executing queries
    ///
    /// # Returns
    ///
    /// A new `MetadataCache` instance with an empty cache
    pub fn new(pool: Pool<MySql>) -> Self {
        Self {
            pool,
            cache: HashMap::new(),
        }
    }

    /// Retrieves a metadata value by its key, using the cache when possible.
    ///
    /// This method first checks the in-memory cache for the requested key.
    /// If the key is not found in the cache, it queries the database and
    /// updates the cache with the result.
    ///
    /// # Arguments
    ///
    /// * `key` - The unique key whose value to retrieve
    ///
    /// # Returns
    ///
    /// * `Ok(String)` - Successfully retrieved the value for the key
    /// * `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist
    ///
    /// # Cache Behavior
    ///
    /// This method:
    /// - Returns cached values without querying the database when possible
    /// - Automatically populates the cache with values fetched from the database
    /// - Does not refresh existing cache entries (use `refresh_cache` for that)
    pub async fn get(&mut self, key: &str) -> Result<String> {
        // Check cache first
        if let Some(value) = self.cache.get(key) {
            return Ok(value.clone());
        }

        // If not in cache, get from database
        let value = get_meta_value(&self.pool, key).await?;

        // Store in cache
        self.cache.insert(key.to_string(), value.clone());

        Ok(value)
    }

    /// Sets a metadata value for a specific key and updates the cache.
    ///
    /// This method updates both the database and the in-memory cache with
    /// the new key-value pair. This ensures that subsequent `get` calls
    /// will return the updated value without requiring a database query.
    ///
    /// # Arguments
    ///
    /// * `key` - The unique key to associate with the value
    /// * `value` - The value to store
    ///
    /// # Returns
    ///
    /// * `Ok(())` - Successfully stored the key-value pair
    /// * `Err(anyhow::Error)` - Failed to store the key-value pair
    ///
    /// # Error Handling
    ///
    /// If the database update fails, the cache is not updated, ensuring
    /// consistency between the cache and the database.
    pub async fn set(&mut self, key: &str, value: &str) -> Result<()> {
        // Update database
        set_meta_value(&self.pool, key, value).await?;

        // Update cache
        self.cache.insert(key.to_string(), value.to_string());

        Ok(())
    }

    /// Refreshes the entire cache from the database.
    ///
    /// This method clears the in-memory cache and reloads all metadata entries
    /// from the database. It's useful when the cache might be stale due to
    /// external changes to the metadata table.
    ///
    /// # Returns
    ///
    /// * `Ok(())` - Successfully refreshed the cache
    /// * `Err(anyhow::Error)` - Failed to refresh the cache
    ///
    /// # Use Cases
    ///
    /// This method is particularly useful in scenarios such as:
    /// - After application startup to prime the cache
    /// - After scheduled maintenance that might have modified metadata
    /// - When cache staleness is detected or suspected
    /// - Periodically in long-running applications to ensure cache freshness
    pub async fn refresh_cache(&mut self) -> Result<()> {
        // Clear cache
        self.cache.clear();

        // Get all metadata entries
        let entries = sqlx::query_as::<_, (String, String)>("SELECT `key`, value FROM metadata")
            .fetch_all(&self.pool)
            .await
            .context("Failed to fetch metadata entries for cache refresh")?;

        // Populate cache
        for (key, value) in entries {
            self.cache.insert(key, value);
        }

        Ok(())
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/mod.rs:

pub mod app;
pub mod audit_log;
pub mod build;
pub mod deployment;
pub mod instance;
pub mod metadata;
pub mod org;
pub mod permission;
pub mod region;
pub mod user;
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/org.rs:

use super::super::tables::Org;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Retrieves all organizations in the system, ordered by creation time.
///
/// This function fetches all organization records from the database, with
/// the most recently created organizations first. It provides a complete view
/// of all organizations in the system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(Vec<Org>)` - Successfully retrieved list of organizations
/// * `Err(anyhow::Error)` - Failed to fetch organizations
///
/// # Use Cases
///
/// Common use cases include:
/// - Administrative dashboards showing all organizations
/// - System-wide reports and analytics
/// - Multi-tenant application management
pub async fn list_orgs(pool: &Pool<MySql>) -> anyhow::Result<Vec<Org>> {
    let orgs = sqlx::query_as::<_, Org>("SELECT * FROM orgs ORDER BY created_at DESC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch organizations")?;

    Ok(orgs)
}

/// Retrieves a specific organization by its unique identifier.
///
/// This function fetches detailed information about a single organization record.
/// It's typically used when specific organization details are needed, such as
/// for displaying organization profiles or handling organization-specific operations.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the organization to retrieve
///
/// # Returns
///
/// * `Ok(Org)` - Successfully retrieved organization information
/// * `Err(anyhow::Error)` - Failed to fetch organization (including if not found)
///
/// # Error Handling
///
/// Returns an error if no organization with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_org_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Org> {
    let org = sqlx::query_as::<_, Org>("SELECT * FROM orgs WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch organization")?;

    Ok(org)
}

/// Creates a new organization in the system.
///
/// This function inserts a new organization record with the provided name.
/// It uses a transaction to ensure data consistency during the creation process.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `name` - Name of the new organization
///
/// # Returns
///
/// * `Ok(Org)` - Successfully created organization record
/// * `Err(anyhow::Error)` - Failed to create organization record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// The created organization will have system-generated values for:
/// - `id` - Auto-incremented primary key
/// - `created_at` - Timestamp of creation
/// - `updated_at` - Initially same as creation timestamp
pub async fn create_org(pool: &Pool<MySql>, name: &str) -> anyhow::Result<Org> {
    let mut tx = pool.begin().await?;

    let org = sqlx::query_as::<_, Org>("INSERT INTO orgs (name) VALUES (?)")
        .bind(name)
        .fetch_one(&mut *tx)
        .await
        .context("Failed to create organization")?;

    tx.commit().await?;
    Ok(org)
}

/// Updates an existing organization's information.
///
/// This function modifies an organization record with the provided name.
/// It also updates the `updated_at` timestamp to reflect the modification time.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the organization to update
/// * `name` - New name for the organization
///
/// # Returns
///
/// * `Ok(Org)` - Successfully updated organization record
/// * `Err(anyhow::Error)` - Failed to update organization
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Error Handling
///
/// Returns an error if no organization with the given ID exists or if a database
/// error occurs during the update operation.
pub async fn update_org(pool: &Pool<MySql>, id: i64, name: &str) -> anyhow::Result<Org> {
    let mut tx = pool.begin().await?;

    let org = sqlx::query_as::<_, Org>(
        "UPDATE orgs SET name = ?, updated_at = CURRENT_TIMESTAMP WHERE id = ?",
    )
    .bind(name)
    .bind(id)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to update organization")?;

    tx.commit().await?;
    Ok(org)
}

/// Deletes an organization from the system.
///
/// This function permanently removes an organization record from the database.
/// It should be used with caution, as it typically has significant implications
/// for associated data and user access.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the organization to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the organization
/// * `Err(anyhow::Error)` - Failed to delete the organization
///
/// # Warning
///
/// This operation is irreversible. Consider the implications before deleting
/// organizations, especially those with active users or resources.
///
/// # Important
///
/// This function only deletes the organization record itself. It does not cascade
/// delete related records such as organization members, applications, or other
/// resources associated with the organization. Consider implementing cascading
/// delete logic or foreign key constraints if needed.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_org(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM orgs WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete organization")?;

    tx.commit().await?;
    Ok(())
}

/// Adds a user as a member of an organization with a specific role.
///
/// This function creates a relationship between a user and an organization,
/// assigning the user a role within that organization. This role typically
/// determines the user's permissions and access level within the organization.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `org_id` - Unique identifier of the organization
/// * `user_id` - Unique identifier of the user to add
/// * `role` - Role to assign to the user within the organization (e.g., "admin", "member")
///
/// # Returns
///
/// * `Ok(())` - Successfully added the user to the organization
/// * `Err(anyhow::Error)` - Failed to add the user to the organization
///
/// # Uniqueness
///
/// This function assumes that the combination of `org_id` and `user_id`
/// must be unique in the orgmember table. If a user is already a member
/// of the organization, the operation will fail with a unique constraint violation.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn add_org_member(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
    role: &str,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("INSERT INTO orgmember (org_id, user_id, role) VALUES (?, ?, ?)")
        .bind(org_id)
        .bind(user_id)
        .bind(role)
        .execute(&mut *tx)
        .await
        .context("Failed to add organization member")?;

    tx.commit().await?;
    Ok(())
}

/// Removes a user from an organization.
///
/// This function deletes the relationship between a user and an organization,
/// effectively revoking the user's membership and access to the organization's resources.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `org_id` - Unique identifier of the organization
/// * `user_id` - Unique identifier of the user to remove
///
/// # Returns
///
/// * `Ok(())` - Successfully removed the user from the organization
/// * `Err(anyhow::Error)` - Failed to remove the user from the organization
///
/// # Important
///
/// This function only removes the membership relationship. It does not perform any
/// cleanup of resources owned by or associated with the user within the organization.
/// Additional logic may be needed to handle resource ownership transfer or deletion.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn remove_org_member(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM orgmember WHERE org_id = ? AND user_id = ?")
        .bind(org_id)
        .bind(user_id)
        .execute(&mut *tx)
        .await
        .context("Failed to remove organization member")?;

    tx.commit().await?;
    Ok(())
}

/// Updates a user's role within an organization.
///
/// This function modifies the role assigned to a user within an organization,
/// which typically affects their permissions and access level. This is useful
/// for promoting or demoting users within the organization's hierarchy.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `org_id` - Unique identifier of the organization
/// * `user_id` - Unique identifier of the user whose role to update
/// * `role` - New role to assign to the user (e.g., "admin", "member")
///
/// # Returns
///
/// * `Ok(())` - Successfully updated the user's role
/// * `Err(anyhow::Error)` - Failed to update the user's role
///
/// # Error Handling
///
/// Returns an error if the user is not a member of the organization or if a database
/// error occurs during the update operation.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Authorization Considerations
///
/// This function only performs the database operation to update a role. It does not
/// implement any authorization logic to determine if the requesting user has permission
/// to change roles. Such checks should be implemented in the business logic layer.
pub async fn update_org_member_role(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
    role: &str,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("UPDATE orgmember SET role = ? WHERE org_id = ? AND user_id = ?")
        .bind(role)
        .bind(org_id)
        .bind(user_id)
        .execute(&mut *tx)
        .await
        .context("Failed to update organization member role")?;

    tx.commit().await?;
    Ok(())
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/permission.rs:

use super::super::tables::{Permission, Role};
use anyhow::Context;
use sqlx::{MySql, Pool};

//=============================================================================
// Role Operations
//=============================================================================

/// Retrieves all roles in the system, ordered by creation time.
///
/// This function fetches all role records from the database, with
/// the most recently created roles first. It provides a complete view
/// of all roles defined in the system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(Vec<Role>)` - Successfully retrieved list of roles
/// * `Err(anyhow::Error)` - Failed to fetch roles
///
/// # Use Cases
///
/// Common use cases include:
/// - Administrative interfaces for role management
/// - Role selection dropdowns in user management interfaces
/// - System audit and compliance reporting
pub async fn list_roles(pool: &Pool<MySql>) -> anyhow::Result<Vec<Role>> {
    let roles = sqlx::query_as::<_, Role>("SELECT * FROM roles ORDER BY created_at DESC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch roles")?;

    Ok(roles)
}

/// Retrieves a specific role by its unique identifier.
///
/// This function fetches detailed information about a single role record.
/// It's typically used when specific role details are needed, such as
/// for displaying role information or editing role properties.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the role to retrieve
///
/// # Returns
///
/// * `Ok(Role)` - Successfully retrieved role information
/// * `Err(anyhow::Error)` - Failed to fetch role (including if not found)
///
/// # Error Handling
///
/// Returns an error if no role with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_role_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Role> {
    let role = sqlx::query_as::<_, Role>("SELECT * FROM roles WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch role")?;

    Ok(role)
}

/// Creates a new role in the system.
///
/// This function inserts a new role record with the provided name and description.
/// Roles are a fundamental component of the role-based access control (RBAC) system,
/// used to group related permissions and assign them to users.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `name` - Name of the new role (should be unique and descriptive)
/// * `description` - Optional description explaining the role's purpose
///
/// # Returns
///
/// * `Ok(Role)` - Successfully created role record
/// * `Err(anyhow::Error)` - Failed to create role record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// Creating a role doesn't automatically assign any permissions to it.
/// Use `assign_permission_to_role` to associate permissions with the newly created role.
pub async fn create_role(
    pool: &Pool<MySql>,
    name: &str,
    description: Option<&str>,
) -> anyhow::Result<Role> {
    let mut tx = pool.begin().await?;

    let role = sqlx::query_as::<_, Role>("INSERT INTO roles (name, description) VALUES (?, ?)")
        .bind(name)
        .bind(description)
        .fetch_one(&mut *tx)
        .await
        .context("Failed to create role")?;

    tx.commit().await?;
    Ok(role)
}

/// Updates an existing role's information.
///
/// This function modifies a role record with the provided name and/or description.
/// It supports partial updates, allowing you to update only the fields that need changing.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the role to update
/// * `name` - Optional new name for the role
/// * `description` - Optional new description for the role
///
/// # Returns
///
/// * `Ok(Role)` - Successfully updated role record
/// * `Err(anyhow::Error)` - Failed to update role
///
/// # Dynamic Query Building
///
/// This function dynamically builds an SQL query based on which parameters are provided.
/// Only the fields specified with Some values will be updated, while None values are ignored.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn update_role(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    description: Option<&str>,
) -> anyhow::Result<Role> {
    let mut tx = pool.begin().await?;

    // Start with base query
    let mut query = String::from("UPDATE roles SET id = id");

    // Add clauses for provided fields
    if let Some(name) = name {
        query.push_str(", name = ?");
    }
    if let Some(description) = description {
        query.push_str(", description = ?");
    }

    // Add WHERE clause
    query.push_str(" WHERE id = ?");

    // Prepare the query
    let mut db_query = sqlx::query_as::<_, Role>(&query);

    // Bind parameters for provided fields
    if let Some(name) = name {
        db_query = db_query.bind(name);
    }
    if let Some(description) = description {
        db_query = db_query.bind(description);
    }

    // Bind the ID parameter
    db_query = db_query.bind(id);

    // Execute the query
    let role = db_query
        .fetch_one(&mut *tx)
        .await
        .context("Failed to update role")?;

    tx.commit().await?;
    Ok(role)
}

/// Deletes a role from the system.
///
/// This function permanently removes a role record from the database.
/// It should be used with caution, as it affects user permissions and
/// may impact system access for users with this role.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the role to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the role
/// * `Err(anyhow::Error)` - Failed to delete the role
///
/// # Warning
///
/// This operation is irreversible. Before deleting a role, consider:
/// - Users with this role will lose the associated permissions
/// - Relationships in role_user and permissions_role tables may need to be cleaned up
/// - System functionality may be affected if critical roles are removed
///
/// # Important
///
/// Depending on the database schema, this operation may:
/// - Fail if foreign key constraints are enforced and the role is in use
/// - Leave orphaned records if cascading deletes are not configured
/// - Remove user access to system features
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_role(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM roles WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete role")?;

    tx.commit().await?;
    Ok(())
}

//=============================================================================
// Permission Operations
//=============================================================================

/// Retrieves all permissions in the system, ordered by ID.
///
/// This function fetches all permission records from the database, providing
/// a complete view of all defined permissions in the system. The results are
/// ordered by ID in ascending order, which typically reflects the order in
/// which permissions were created.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
/// * `Err(anyhow::Error)` - Failed to fetch permissions
///
/// # Use Cases
///
/// Common use cases include:
/// - Administrative interfaces for permission management
/// - Permission assignment interfaces when configuring roles
/// - System audit and compliance reporting
pub async fn list_permissions(pool: &Pool<MySql>) -> anyhow::Result<Vec<Permission>> {
    let permissions = sqlx::query_as::<_, Permission>("SELECT * FROM permissions ORDER BY id ASC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch permissions")?;

    Ok(permissions)
}

/// Retrieves a specific permission by its unique identifier.
///
/// This function fetches detailed information about a single permission record.
/// It's typically used when specific permission details are needed, such as
/// for displaying permission information or checking permission properties.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the permission to retrieve
///
/// # Returns
///
/// * `Ok(Permission)` - Successfully retrieved permission information
/// * `Err(anyhow::Error)` - Failed to fetch permission (including if not found)
///
/// # Error Handling
///
/// Returns an error if no permission with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_permission_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Permission> {
    let permission = sqlx::query_as::<_, Permission>("SELECT * FROM permissions WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch permission")?;

    Ok(permission)
}

/// Creates a new permission in the system.
///
/// This function inserts a new permission record with the provided name,
/// description, and resource type. Permissions are a fundamental component
/// of the role-based access control (RBAC) system, representing specific
/// actions that can be performed on system resources.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `name` - Name of the new permission (should be unique and descriptive)
/// * `description` - Optional description explaining the permission's purpose
/// * `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")
///
/// # Returns
///
/// * `Ok(Permission)` - Successfully created permission record
/// * `Err(anyhow::Error)` - Failed to create permission record
///
/// # Permission Naming
///
/// Permission names are typically formatted as verb-noun pairs describing an action
/// on a resource type, such as "create-app", "read-user", or "deploy-application".
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// Creating a permission doesn't automatically assign it to any roles.
/// Use `assign_permission_to_role` to associate the permission with roles.
pub async fn create_permission(
    pool: &Pool<MySql>,
    name: &str,
    description: Option<String>,
    resource_type: String,
) -> anyhow::Result<Permission> {
    let mut tx = pool.begin().await?;

    let permission = sqlx::query_as::<_, Permission>(
        "INSERT INTO permissions (name, description, resource_type) VALUES (?, ?, ?)",
    )
    .bind(name)
    .bind(description)
    .bind(resource_type)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create permission")?;

    tx.commit().await?;
    Ok(permission)
}

/// Updates an existing permission's information.
///
/// This function modifies a permission record with the provided name,
/// description, and/or resource type. It supports partial updates,
/// allowing you to update only the fields that need changing.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the permission to update
/// * `name` - Optional new name for the permission
/// * `description` - Optional new description for the permission
/// * `resource_type` - Optional new resource type for the permission
///
/// # Returns
///
/// * `Ok(Permission)` - Successfully updated permission record
/// * `Err(anyhow::Error)` - Failed to update permission
///
/// # Dynamic Query Building
///
/// This function dynamically builds an SQL query based on which parameters
/// are provided. Only the fields specified with Some values will be updated,
/// while None values are ignored.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Important
///
/// Changing a permission's properties may affect the behavior of the RBAC system.
/// Consider the impact on existing roles and users before making changes,
/// especially to the name or resource_type fields.
pub async fn update_permission(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    description: Option<&str>,
    resource_type: Option<&str>,
) -> anyhow::Result<Permission> {
    // Define which fields are being updated
    let update_fields = [
        (name.is_some(), "name = ?"),
        (description.is_some(), "description = ?"),
        (resource_type.is_some(), "resource_type = ?"),
    ];

    // Build update query with only the fields that have values
    let field_clauses = update_fields
        .iter()
        .filter(|(has_value, _)| *has_value)
        .enumerate()
        .map(|(i, (_, field))| {
            if i == 0 {
                format!(" SET {}", field)
            } else {
                format!(", {}", field)
            }
        })
        .collect::<String>();

    let query = format!("UPDATE permissions{} WHERE id = ?", field_clauses);

    // Start binding parameters
    let mut db_query = sqlx::query_as::<_, Permission>(&query);

    // Bind parameters
    if let Some(val) = name {
        db_query = db_query.bind(val);
    }
    if let Some(val) = description {
        db_query = db_query.bind(val);
    }
    if let Some(val) = resource_type {
        db_query = db_query.bind(val);
    }

    // Bind the ID parameter
    db_query = db_query.bind(id);

    // Execute the query in a transaction
    let mut tx = pool.begin().await?;
    let permission = db_query
        .fetch_one(&mut *tx)
        .await
        .context("Failed to update permission")?;

    tx.commit().await?;
    Ok(permission)
}

/// Deletes a permission from the system.
///
/// This function permanently removes a permission record from the database.
/// It should be used with caution, as it affects role capabilities and
/// may impact system access control.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the permission to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the permission
/// * `Err(anyhow::Error)` - Failed to delete the permission
///
/// # Warning
///
/// This operation is irreversible. Before deleting a permission, consider:
/// - Roles with this permission will lose the associated capability
/// - Relationships in permissions_role table may need to be cleaned up
/// - System functionality may be affected if critical permissions are removed
///
/// # Important
///
/// Depending on the database schema, this operation may:
/// - Fail if foreign key constraints are enforced and the permission is in use
/// - Leave orphaned records if cascading deletes are not configured
/// - Affect user access to system features
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_permission(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM permissions WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete permission")?;

    tx.commit().await?;
    Ok(())
}

//=============================================================================
// Role-Permission Operations
//=============================================================================

/// Assigns a permission to a role.
///
/// This function creates an association between a permission and a role,
/// granting the capability represented by the permission to users who have
/// the specified role. This is a core operation in the RBAC system for
/// building role capabilities.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `permission_id` - Unique identifier of the permission to assign
/// * `role_id` - Unique identifier of the role to receive the permission
///
/// # Returns
///
/// * `Ok(())` - Successfully assigned the permission to the role
/// * `Err(anyhow::Error)` - Failed to assign the permission
///
/// # Uniqueness
///
/// This function assumes that the combination of `permission_id` and `role_id`
/// must be unique in the permissions_role table. If this association already
/// exists, the operation will fail with a unique constraint violation.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// After this operation, all users who have the specified role will effectively
/// gain the assigned permission.
pub async fn assign_permission_to_role(
    pool: &Pool<MySql>,
    permission_id: i64,
    role_id: i64,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("INSERT INTO permissions_role (permissions_id, role_id) VALUES (?, ?)")
        .bind(permission_id)
        .bind(role_id)
        .execute(&mut *tx)
        .await
        .context("Failed to assign permission to role")?;

    tx.commit().await?;
    Ok(())
}

/// Removes a permission from a role.
///
/// This function deletes the association between a permission and a role,
/// revoking the capability represented by the permission from users who have
/// the specified role. This is used to adjust role capabilities in the RBAC system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `permission_id` - Unique identifier of the permission to remove
/// * `role_id` - Unique identifier of the role from which to remove the permission
///
/// # Returns
///
/// * `Ok(())` - Successfully removed the permission from the role
/// * `Err(anyhow::Error)` - Failed to remove the permission
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// After this operation, users who have the specified role will no longer have the
/// capability granted by this permission, unless they have another role that includes it.
pub async fn remove_permission_from_role(
    pool: &Pool<MySql>,
    permission_id: i64,
    role_id: i64,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM permissions_role WHERE permissions_id = ? AND role_id = ?")
        .bind(permission_id)
        .bind(role_id)
        .execute(&mut *tx)
        .await
        .context("Failed to remove permission from role")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves all permissions associated with a specific role.
///
/// This function fetches all permissions that have been assigned to a given role.
/// It's useful for displaying role capabilities or checking the full set of
/// permissions granted by a particular role.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `role_id` - Unique identifier of the role whose permissions to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Permission>)` - Successfully retrieved list of permissions for the role
/// * `Err(anyhow::Error)` - Failed to fetch role permissions
///
/// # Query Details
///
/// This function performs a JOIN operation between the permissions and permissions_role
/// tables to find all permissions associated with the specified role.
pub async fn get_role_permissions(
    pool: &Pool<MySql>,
    role_id: i64,
) -> anyhow::Result<Vec<Permission>> {
    let permissions = sqlx::query_as::<_, Permission>(
        r#"SELECT p.* FROM permissions p
        JOIN permissions_role pr ON p.id = pr.permissions_id
        WHERE pr.role_id = ?
        ORDER BY p.created_at DESC"#,
    )
    .bind(role_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch role permissions")?;

    Ok(permissions)
}

//=============================================================================
// User-Role Operations
//=============================================================================

/// Assigns a role to a user.
///
/// This function creates an association between a user and a role,
/// granting the user all permissions associated with that role.
/// This is a core operation in the RBAC system for controlling user access.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Unique identifier of the user to receive the role
/// * `role_id` - Unique identifier of the role to assign
///
/// # Returns
///
/// * `Ok(())` - Successfully assigned the role to the user
/// * `Err(anyhow::Error)` - Failed to assign the role
///
/// # Uniqueness
///
/// This function assumes that the combination of `user_id` and `role_id`
/// must be unique in the role_user table. If this association already exists,
/// the operation will fail with a unique constraint violation.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// After this operation, the user will have all permissions associated with
/// the assigned role, as determined by the permissions_role table.
pub async fn assign_role_to_user(
    pool: &Pool<MySql>,
    user_id: i64,
    role_id: i64,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("INSERT INTO role_user (user_id, role_id) VALUES (?, ?)")
        .bind(user_id)
        .bind(role_id)
        .execute(&mut *tx)
        .await
        .context("Failed to assign role to user")?;

    tx.commit().await?;
    Ok(())
}

/// Removes a role from a user.
///
/// This function deletes the association between a user and a role,
/// revoking all permissions granted by that role from the user.
/// This is used to adjust user access in the RBAC system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Unique identifier of the user from whom to remove the role
/// * `role_id` - Unique identifier of the role to remove
///
/// # Returns
///
/// * `Ok(())` - Successfully removed the role from the user
/// * `Err(anyhow::Error)` - Failed to remove the role
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// After this operation, the user will no longer have the permissions granted
/// by this role, unless they have other roles that include the same permissions.
pub async fn remove_role_from_user(
    pool: &Pool<MySql>,
    user_id: i64,
    role_id: i64,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM role_user WHERE user_id = ? AND role_id = ?")
        .bind(user_id)
        .bind(role_id)
        .execute(&mut *tx)
        .await
        .context("Failed to remove role from user")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves all roles assigned to a specific user.
///
/// This function fetches all roles that have been assigned to a given user.
/// It's useful for displaying user roles or checking role-based access control.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Unique identifier of the user whose roles to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Role>)` - Successfully retrieved list of roles for the user
/// * `Err(anyhow::Error)` - Failed to fetch user roles
///
/// # Query Details
///
/// This function performs a JOIN operation between the roles and role_user
/// tables to find all roles associated with the specified user.
pub async fn get_user_roles(pool: &Pool<MySql>, user_id: i64) -> anyhow::Result<Vec<Role>> {
    let roles = sqlx::query_as::<_, Role>(
        r#"SELECT r.* FROM roles r
        JOIN role_user ru ON r.id = ru.role_id
        WHERE ru.user_id = ?
        ORDER BY r.created_at DESC"#,
    )
    .bind(user_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch user roles")?;

    Ok(roles)
}

/// Retrieves all permissions effectively granted to a specific user.
///
/// This function computes the complete set of permissions a user has based on
/// all their assigned roles. It eliminates duplicate permissions when a user
/// has multiple roles that grant the same permission.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Unique identifier of the user whose permissions to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Permission>)` - Successfully retrieved list of user permissions
/// * `Err(anyhow::Error)` - Failed to fetch user permissions
///
/// # Query Details
///
/// This function performs multiple JOIN operations across the permissions,
/// permissions_role, and role_user tables to calculate the effective permissions
/// for a user based on all their assigned roles.
///
/// # Performance Considerations
///
/// This query can be relatively expensive in systems with many roles and permissions.
/// Consider caching the results when appropriate, especially for frequently accessed users.
pub async fn get_user_permissions(
    pool: &Pool<MySql>,
    user_id: i64,
) -> anyhow::Result<Vec<Permission>> {
    let permissions = sqlx::query_as::<_, Permission>(
        r#"SELECT DISTINCT p.* FROM permissions p
        JOIN permissions_role pr ON p.id = pr.permissions_id
        JOIN role_user ru ON pr.role_id = ru.role_id
        WHERE ru.user_id = ?
        ORDER BY p.created_at DESC"#,
    )
    .bind(user_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch user permissions")?;

    Ok(permissions)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/region.rs:

use super::super::tables::Region;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Retrieves a paginated list of deployment regions.
///
/// This function fetches regions from the database with optional pagination support.
/// Results are ordered by creation time with the most recently created regions first.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `limit` - Optional maximum number of regions to return (defaults to 100 if not specified)
/// * `offset` - Optional number of regions to skip (for pagination)
///
/// # Returns
///
/// * `Ok(Vec<Region>)` - Successfully retrieved list of regions
/// * `Err(anyhow::Error)` - Failed to fetch regions
///
/// # Dynamic Query Building
///
/// This function uses SQLx's QueryBuilder to dynamically construct a SQL query
/// based on whether pagination parameters are provided. This approach is more
/// efficient than building strings manually and protects against SQL injection.
///
/// # Pagination
///
/// When both `limit` and `offset` are provided, standard SQL pagination is applied.
/// If only `limit` is provided, just the first N records are returned.
/// If neither is provided, all regions are returned (with a safety limit of 100).
pub async fn list_regions(
    pool: &Pool<MySql>,
    limit: Option<i64>,
    offset: Option<i64>,
) -> anyhow::Result<Vec<Region>> {
    let mut query_builder =
        sqlx::QueryBuilder::new("SELECT * FROM regions ORDER BY created_at DESC");

    if limit.is_some() || offset.is_some() {
        query_builder.push(" LIMIT ");
        query_builder.push_bind(limit.unwrap_or(100));

        if offset.is_some() {
            query_builder.push(" OFFSET ");
            query_builder.push_bind(offset.unwrap());
        }
    }

    let query = query_builder.build_query_as::<Region>();

    let regions = query
        .fetch_all(pool)
        .await
        .context("Failed to fetch regions")?;

    Ok(regions)
}

/// Retrieves a specific region by its unique identifier.
///
/// This function fetches detailed information about a single region record.
/// It's typically used when specific region details are needed, such as
/// for displaying region information or resource allocation.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the region to retrieve
///
/// # Returns
///
/// * `Ok(Region)` - Successfully retrieved region information
/// * `Err(anyhow::Error)` - Failed to fetch region (including if not found)
///
/// # Error Handling
///
/// Returns an error if no region with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_region_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Region> {
    let region = sqlx::query_as::<_, Region>("SELECT * FROM regions WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch region")?;

    Ok(region)
}

/// Creates a new deployment region in the system.
///
/// This function registers a new region for application deployments.
/// Regions typically represent geographical deployment locations or
/// distinct cloud provider environments.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `name` - Name of the region (typically a geographical identifier like "us-east", "eu-west")
/// * `provider` - Cloud or infrastructure provider (e.g., "aws", "gcp", "azure", "on-prem")
/// * `status` - Initial status of the region (e.g., "provisioning", "active", "maintenance")
///
/// # Returns
///
/// * `Ok(Region)` - Successfully created region record
/// * `Err(anyhow::Error)` - Failed to create region record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Common Region States
///
/// Typical region status values include:
/// - "provisioning" - Region is being set up and not yet ready for deployments
/// - "active" - Region is fully operational and can accept deployments
/// - "maintenance" - Region is temporarily unavailable for new deployments
/// - "deprecated" - Region is being phased out, no new deployments accepted
/// - "unavailable" - Region is not currently operational
pub async fn create_region(
    pool: &Pool<MySql>,
    name: &str,
    provider: &str,
    status: &str,
) -> anyhow::Result<Region> {
    let mut tx = pool.begin().await?;

    let region = sqlx::query_as::<_, Region>(
        "INSERT INTO regions (name, provider, status) VALUES (?, ?, ?)",
    )
    .bind(name)
    .bind(provider)
    .bind(status)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create region")?;

    tx.commit().await?;
    Ok(region)
}

/// Updates the status of an existing deployment region.
///
/// This function changes the operational status of a region, which affects
/// whether new deployments can be directed to it. Status changes are critical
/// operations that can affect application availability and deployment strategies.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the region to update
/// * `status` - New status for the region (e.g., "active", "maintenance", "unavailable")
///
/// # Returns
///
/// * `Ok(Region)` - Successfully updated region record
/// * `Err(anyhow::Error)` - Failed to update region
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Operational Impact
///
/// Changing a region's status may have significant operational impacts:
/// - Setting to "maintenance" or "unavailable" prevents new deployments
/// - Status changes should be coordinated with deployment schedules
/// - Monitoring systems may need to be updated based on region status
/// - Load balancers may need reconfiguration after status changes
pub async fn update_region_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
) -> anyhow::Result<Region> {
    let mut tx = pool.begin().await?;

    let region = sqlx::query_as::<_, Region>("UPDATE regions SET status = ? WHERE id = ?")
        .bind(status)
        .bind(id)
        .fetch_one(&mut *tx)
        .await
        .context("Failed to update region status")?;

    tx.commit().await?;
    Ok(region)
}

/// Deletes a deployment region from the system.
///
/// This function permanently removes a region record from the database.
/// It should be used with extreme caution, as it may affect deployed applications
/// and infrastructure allocation.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the region to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the region
/// * `Err(anyhow::Error)` - Failed to delete the region
///
/// # Warning
///
/// This operation is irreversible and potentially dangerous. Instead of deleting
/// regions, consider changing their status to "deprecated" or "unavailable" first,
/// and ensure no active deployments exist in the region before deletion.
///
/// # Cascading Effects
///
/// Depending on the database schema and application logic:
/// - Deployed applications in this region may lose their region reference
/// - Foreign key constraints may prevent deletion if the region is in use
/// - Monitoring, billing, and operational systems may be affected
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_region(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM regions WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete region")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves all active deployment regions.
///
/// This function fetches all regions with a status of "active", indicating
/// they are available for new deployments. It's typically used for deployment
/// target selection and region availability displays.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(Vec<Region>)` - Successfully retrieved list of active regions
/// * `Err(anyhow::Error)` - Failed to fetch active regions
///
/// # Use Cases
///
/// Common use cases include:
/// - Populating region selection dropdowns in deployment interfaces
/// - Determining valid deployment targets for automated processes
/// - Calculating resource availability across active regions
/// - Health status dashboards showing operational deployment locations
///
/// # Query Details
///
/// Results are filtered by status="active" and ordered by creation time,
/// with the most recently created regions appearing first in the list.
pub async fn get_active_regions(pool: &Pool<MySql>) -> anyhow::Result<Vec<Region>> {
    let regions = sqlx::query_as::<_, Region>(
        "SELECT * FROM regions WHERE status = 'active' ORDER BY created_at DESC",
    )
    .fetch_all(pool)
    .await
    .context("Failed to fetch active regions")?;

    Ok(regions)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/user.rs:

use super::super::tables::User;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Retrieves all users in the system, ordered by creation time.
///
/// This function fetches all user records from the database, with
/// the most recently created users first. It provides a complete view
/// of all users registered in the system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(Vec<User>)` - Successfully retrieved list of users
/// * `Err(anyhow::Error)` - Failed to fetch users
///
/// # Use Cases
///
/// Common use cases include:
/// - Administrative dashboards showing all system users
/// - User management interfaces
/// - User activity reports and analytics
pub async fn list_users(pool: &Pool<MySql>) -> anyhow::Result<Vec<User>> {
    let users = sqlx::query_as::<_, User>("SELECT * FROM users ORDER BY created_at DESC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch users")?;

    Ok(users)
}

/// Retrieves a specific user by their unique identifier.
///
/// This function fetches detailed information about a single user record.
/// It's typically used when specific user details are needed, such as
/// for displaying user profiles or performing user-specific operations.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the user to retrieve
///
/// # Returns
///
/// * `Ok(User)` - Successfully retrieved user information
/// * `Err(anyhow::Error)` - Failed to fetch user (including if not found)
///
/// # Error Handling
///
/// Returns an error if no user with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_user_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<User> {
    let user = sqlx::query_as::<_, User>("SELECT * FROM users WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch user")?;

    Ok(user)
}

/// Retrieves a user by their email address.
///
/// This function fetches a user record based on their email address, which
/// serves as a unique identifier in many authentication and user management
/// scenarios. It's commonly used during login processes and for email verification.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `email` - Email address of the user to retrieve
///
/// # Returns
///
/// * `Ok(User)` - Successfully retrieved user information
/// * `Err(anyhow::Error)` - Failed to fetch user (including if not found)
///
/// # Error Handling
///
/// Returns an error if no user with the given email exists or if a database
/// error occurs during the query execution.
///
/// # Note
///
/// This function assumes email addresses are unique in the system. If your
/// database schema does not enforce this constraint, it's possible to retrieve
/// multiple users with the same email, in which case this function would return
/// the first match.
pub async fn get_user_by_email(pool: &Pool<MySql>, email: &str) -> anyhow::Result<User> {
    let user = sqlx::query_as::<_, User>("SELECT * FROM users WHERE email = ?")
        .bind(email)
        .fetch_one(pool)
        .await
        .context("Failed to fetch user by email")?;

    Ok(user)
}

/// Creates a new user in the system.
///
/// This function inserts a new user record with the provided information.
/// New users are created with the 'active' flag set to true by default.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `email` - User's email address (must be unique)
/// * `name` - User's display name
/// * `password` - User's password (should be pre-hashed for security)
/// * `salt` - Cryptographic salt used in the password hashing process
///
/// # Returns
///
/// * `Ok(User)` - Successfully created user record
/// * `Err(anyhow::Error)` - Failed to create user record
///
/// # Security Considerations
///
/// This function expects the password to be pre-hashed before being passed in.
/// It does not perform any password hashing itself, as this is typically handled
/// by a higher-level security service. Never pass plain text passwords to this function.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn create_user(
    pool: &Pool<MySql>,
    email: &str,
    name: &str,
    password: &str, // Should be pre-hashed
    salt: &str,
) -> anyhow::Result<User> {
    let mut tx = pool.begin().await?;

    let user = sqlx::query_as::<_, User>(
        r#"INSERT INTO users (
            email, name, password, salt, active
        ) VALUES (?, ?, ?, ?, true)"#,
    )
    .bind(email)
    .bind(name)
    .bind(password)
    .bind(salt)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create user")?;

    tx.commit().await?;
    Ok(user)
}

/// Updates an existing user's information.
///
/// This function modifies a user record with the provided information.
/// It supports partial updates, allowing you to update only the fields that need changing.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the user to update
/// * `name` - Optional new name for the user
/// * `email` - Optional new email address for the user
/// * `active` - Optional new active status for the user
///
/// # Returns
///
/// * `Ok(User)` - Successfully updated user record
/// * `Err(anyhow::Error)` - Failed to update user
///
/// # Dynamic Query Building
///
/// This function dynamically builds an SQL query based on which parameters are provided.
/// Only the fields specified with Some values will be updated, while None values are ignored.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// This function does not support updating passwords. Password updates should be
/// handled by a dedicated function with appropriate security measures.
pub async fn update_user(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    email: Option<&str>,
    active: Option<bool>,
) -> anyhow::Result<User> {
    let mut tx = pool.begin().await?;

    let mut query = String::from("UPDATE users SET updated_at = CURRENT_TIMESTAMP");

    if let Some(name) = name {
        query.push_str(", name = ?");
    }
    if let Some(email) = email {
        query.push_str(", email = ?");
    }
    if let Some(active) = active {
        query.push_str(", active = ?");
    }

    query.push_str(" WHERE id = ?");

    let mut db_query = sqlx::query_as::<_, User>(&query);

    if let Some(name) = name {
        db_query = db_query.bind(name);
    }
    if let Some(email) = email {
        db_query = db_query.bind(email);
    }
    if let Some(active) = active {
        db_query = db_query.bind(active);
    }

    db_query = db_query.bind(id);

    let user = db_query
        .fetch_one(&mut *tx)
        .await
        .context("Failed to update user")?;

    tx.commit().await?;
    Ok(user)
}

/// Deletes a user from the system.
///
/// This function permanently removes a user record from the database.
/// It should be used with caution, as it typically has significant implications
/// for data integrity and user experience.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the user to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the user
/// * `Err(anyhow::Error)` - Failed to delete the user
///
/// # Warning
///
/// This operation is irreversible. Consider the implications before deleting
/// users, especially those with existing data or relationships in the system.
/// For many applications, it may be preferable to deactivate users by setting
/// their 'active' flag to false rather than deleting them completely.
///
/// # Important
///
/// This function only deletes the user record itself. It does not cascade
/// delete related records such as user roles, permissions, or content created
/// by the user. Consider implementing cascading delete logic or foreign key
/// constraints if needed.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_user(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM users WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete user")?;

    tx.commit().await?;
    Ok(())
}

/// Authenticates a user using email and password.
///
/// This function attempts to retrieve a user record with the provided email
/// and hashed password combination. It's used during login processes to verify
/// user credentials.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `email` - Email address entered by the user
/// * `password` - Password entered by the user (should be pre-hashed)
///
/// # Returns
///
/// * `Ok(User)` - Successfully authenticated user
/// * `Err(anyhow::Error)` - Authentication failed or user doesn't exist
///
/// # Security Considerations
///
/// This function expects the password to be pre-hashed before being passed in.
/// It does not perform any password hashing itself, as this is typically handled
/// by a higher-level security service that:
///
/// 1. Retrieves the user and their salt using `get_user_by_email`
/// 2. Uses the salt to hash the provided password
/// 3. Calls this function with the properly hashed password
///
/// # Error Handling
///
/// For security reasons, this function provides a generic error message
/// regardless of whether the email wasn't found or the password was incorrect.
/// This prevents information leakage about existing email addresses.
pub async fn login_user(
    pool: &Pool<MySql>,
    email: &str,
    password: &str, // Should be pre-hashed
) -> anyhow::Result<User> {
    let user = sqlx::query_as::<_, User>("SELECT * FROM users WHERE email = ? AND password = ?")
        .bind(email)
        .bind(password)
        .fetch_one(pool)
        .await
        .context("Failed to login user")?;

    Ok(user)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/tables.rs:

use chrono::{DateTime, Utc};
use serde::{Deserialize, Serialize};

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct User {
    pub id: i64,
    pub name: String,
    pub salt: String,
    pub email: String,
    pub active: bool,
    pub password: String,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
    pub last_login_at: Option<DateTime<Utc>>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct App {
    pub id: i64,
    pub name: String,
    pub org_id: i64,
    pub git_repo: Option<String>,
    pub region_id: Option<i64>,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
    pub git_branch: Option<String>,
    pub maintenance_mode: bool,
    pub container_image_url: Option<String>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Org {
    pub id: i64,
    pub name: String,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Region {
    pub id: i64,
    pub name: String,
    pub provider: String, // enum in DB: 'kubernetes' or 'custom'
    pub status: String,   // enum in DB: 'active', 'maintenance', 'offline'
    pub created_at: DateTime<Utc>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Role {
    pub id: i64,
    pub name: String,
    pub created_at: DateTime<Utc>,
    pub description: Option<String>,
}

#[derive(Debug, sqlx::FromRow, Serialize, Deserialize)]
pub struct Permission {
    pub id: i64,
    pub name: String,
    pub created_at: DateTime<Utc>,
    pub description: Option<String>,
    pub resource_type: Option<String>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Build {
    pub id: i64,
    pub app_id: i64,
    pub source_version: Option<String>,
    pub commit_sha: Option<String>,
    pub commit_message: Option<String>,
    pub author: Option<String>,
    pub status: String, // enum: 'pending', 'building', 'succeeded', 'failed', 'canceled'
    pub build_pack_used: Option<String>,
    pub build_pack_url: Option<String>,
    pub build_pack_version: Option<String>,
    pub build_image: Option<String>,
    pub build_arguments: Option<serde_json::Value>,
    pub build_environment: Option<serde_json::Value>,
    pub build_cache_key: Option<String>,
    pub log_url: Option<String>,
    pub artifact_url: Option<String>,
    pub artifact_checksum: Option<String>,
    pub artifact_size: Option<i64>,
    pub error_message: Option<String>,
    pub started_at: Option<DateTime<Utc>>,
    pub completed_at: Option<DateTime<Utc>>,
    pub build_duration: Option<i32>, // in seconds
    pub created_at: DateTime<Utc>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Deployment {
    pub id: i64,
    pub status: String, // enum: 'pending', 'in_progress', 'deployed', 'failed'
    pub app_id: i64,
    pub build_id: i64,
    pub created_at: DateTime<Utc>,
    pub started_at: Option<DateTime<Utc>>,
    pub completed_at: Option<DateTime<Utc>>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Instance {
    pub id: i64,
    pub app_id: i64,
    pub instance_type: String,
    pub guid: String,
    pub status: String, // enum: 'running', 'starting', 'stopping', 'stopped', 'crashed', 'terminated', 'unknown'
    pub container_id: Option<String>,
    pub container_ip: Option<String>,
    pub allocation_id: Option<i64>,
    pub node_id: Option<i64>,
    pub instance_index: i32,
    pub last_health_check: Option<DateTime<Utc>>,
    pub health_status: String, // enum: 'healthy', 'unhealthy', 'unknown'
    pub cpu_usage: Option<f64>,
    pub memory_usage: Option<f64>,
    pub disk_usage: Option<f64>,
    pub uptime: Option<i32>,
    pub restart_count: Option<i32>,
    pub last_restart_reason: Option<String>,
    pub start_time: Option<DateTime<Utc>>,
    pub stop_time: Option<DateTime<Utc>>,
    pub exit_code: Option<i32>,
    pub exit_reason: Option<String>,
    pub scheduler_metadata: Option<serde_json::Value>,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}

#[derive(Debug, sqlx::FromRow, Serialize, Deserialize)]
pub struct AuditLog {
    pub id: i64,
    pub org_id: Option<i64>,
    pub action: String,
    pub user_id: Option<i64>,
    pub created_at: DateTime<Utc>,
    pub resource_id: Option<String>,
    pub resource_type: String,
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/leader.rs:

use std::sync::Arc;
use std::time::Duration;
use tokio::sync::RwLock;
use tokio::time;

use crate::state::SharedState;
use crate::CLUSTER_MANAGER;

/// Manages leader election in the OmniOrchestrator cluster.
///
/// The LeaderElection module is responsible for determining which node in the cluster
/// should act as the leader. It implements a simple deterministic leader election
/// algorithm based on node IDs to ensure that exactly one node assumes the leader role.
///
/// Leader election is a critical component in distributed systems that ensures:
/// - Coordination responsibilities are clearly assigned
/// - A single point of truth exists for cluster-wide decisions
/// - System stability is maintained through consistent leadership
///
/// The election process runs periodically to accommodate cluster changes such as
/// nodes joining or leaving the system.
pub struct LeaderElection {
    /// Unique identifier for the current node
    node_id: Arc<str>,

    /// Shared state that tracks leadership status and cluster information
    state: Arc<RwLock<SharedState>>,

    /// Timestamp of the last heartbeat received
    /// This can be used for more sophisticated leader election algorithms
    /// that take into account node responsiveness
    #[allow(unused)]
    last_heartbeat: Arc<RwLock<std::time::Instant>>,
}

impl LeaderElection {
    /// Creates a new LeaderElection instance.
    ///
    /// Initializes the leader election module with the current node's identity
    /// and a reference to the shared state. The last_heartbeat is initialized to
    /// the current time.
    ///
    /// # Arguments
    ///
    /// * `node_id` - Unique identifier for the current node
    /// * `state` - Shared state for tracking leadership status
    ///
    /// # Returns
    ///
    /// A new LeaderElection instance ready to begin the election process
    pub fn new(node_id: Arc<str>, state: Arc<RwLock<SharedState>>) -> Self {
        Self {
            node_id,
            state,
            last_heartbeat: Arc::new(RwLock::new(std::time::Instant::now())),
        }
    }

    /// Starts the leader election process.
    ///
    /// This method begins a continuous cycle of leader elections at a fixed interval.
    /// Once started, it will periodically execute the election_cycle method to
    /// determine the current leader based on the existing cluster composition.
    ///
    /// The election happens every 5 seconds, which provides a balance between
    /// responsiveness to cluster changes and system overhead.
    ///
    /// # Note
    ///
    /// This method runs indefinitely in a loop and should typically be
    /// spawned in its own task or thread.
    pub async fn start(&self) {
        // Create a timer that ticks every 5 seconds
        let mut interval = time::interval(Duration::from_secs(5));

        // Run the election cycle on each tick
        loop {
            interval.tick().await;
            self.election_cycle().await;
        }
    }

    /// Performs a single leader election cycle.
    ///
    /// This method implements the core leader election algorithm, which follows
    /// these steps:
    /// 1. Retrieve all nodes in the cluster
    /// 2. Sort the nodes by ID for deterministic selection
    /// 3. Select the first node in the sorted list as the leader
    /// 4. Update the shared state with the election results
    ///
    /// The algorithm is intentionally simple and deterministic, ensuring that all
    /// nodes will independently arrive at the same conclusion about who the leader is,
    /// without requiring additional communication.
    ///
    /// # Special Cases
    ///
    /// - If the cluster contains only one node, that node becomes the leader.
    /// - If the cluster contains no nodes (which shouldn't happen as the current node
    ///   should always be included), the current node becomes the leader by default.
    ///
    /// # Side Effects
    ///
    /// - Updates the shared state to reflect the new leader
    /// - Logs information about the election process and results
    async fn election_cycle(&self) {
        // Get reference to cluster manager and retrieve all nodes
        let cluster_manager = CLUSTER_MANAGER.read().await;
        let nodes = cluster_manager.get_nodes_and_self().await;

        // Log participating nodes for debugging
        log::info!("Nodes participating in election:");
        for node in &nodes {
            log::info!("  - {}", node.id);
        }

        // Acquire write lock on shared state to update leadership information
        let mut state = self.state.write().await;

        // Sort nodes by ID for deterministic leader selection
        // This ensures all nodes will independently choose the same leader
        let mut sorted_nodes = nodes.clone();
        sorted_nodes.sort_by(|a, b| a.id.cmp(&b.id));
        log::info!("Sorted nodes: {:?}", sorted_nodes);

        // Handle the case where this is the only node (or no nodes, which shouldn't happen)
        if sorted_nodes.is_empty() {
            state.is_leader = true;
            state.leader_id = Some(self.node_id.clone());
            log::info!("Single node {} becoming leader", self.node_id);
            return;
        }

        // First node in sorted list becomes leader
        let leader = &sorted_nodes[0];
        let is_self_leader = leader.id == self.node_id;
        log::info!("Leader logic: {} == {}", leader.id, self.node_id);

        // Update state with leader information
        state.is_leader = is_self_leader;
        state.leader_id = Some(leader.id.clone());

        // Log election results
        log::info!("Leader elected: {})", leader.id);
        log::info!(
            "This node ({}) is {}",
            self.node_id,
            if is_self_leader { "leader" } else { "follower" }
        );
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/logger.rs:

use std::fs::OpenOptions;
use std::io::{self, Write};
use std::sync::Arc;

use colored::Colorize;
use lazy_static::lazy_static;
use log::{Level, Log, Metadata, Record};
// use once_cell::sync::Lazy;
use parking_lot::Mutex;

lazy_static! {
    pub static ref LOGGER: DynamicLogger = DynamicLogger::new();
}

// A logger that dynamically switches between file and stdout
pub struct DynamicLogger {
    pub writer: Arc<Mutex<Box<dyn Write + Send>>>,
}

impl Default for DynamicLogger {
    fn default() -> Self {
        Self::new()
    }
}

impl DynamicLogger {
    pub fn new() -> Self {
        Self {
            writer: Arc::new(Mutex::new(Box::new(io::stdout()))),
        }
    }

    pub fn write_to_file(&self, file_path: &str) {
        let file = OpenOptions::new()
            .create(true)
            .append(true)
            .open(file_path)
            .expect("Failed to open log file");

        *self.writer.lock() = Box::new(file);
    }

    pub fn write_to_stdout(&self) {
        *self.writer.lock() = Box::new(io::stdout());
    }

    fn colorize_level(level: Level) -> colored::ColoredString {
        match level {
            Level::Error => "ERROR".red(),
            Level::Warn => "WARN".yellow(),
            Level::Info => "INFO".green(),
            Level::Debug => "DEBUG".blue(),
            Level::Trace => "TRACE".cyan(),
        }
    }
}

impl Log for DynamicLogger {
    fn enabled(&self, metadata: &Metadata) -> bool {
        let target = metadata.target();
        let is_relevant_target = target.starts_with("wgpu")
            || target.starts_with("winit")
            || target.starts_with(env!("CARGO_PKG_NAME")); // Current crate name

        is_relevant_target && metadata.level() <= Level::Debug
    }

    fn log(&self, record: &Record) {
        if self.enabled(record.metadata()) {
            let mut writer = self.writer.lock();
            let level = Self::colorize_level(record.level()); // Apply coloring
            writeln!(
                writer,
                "{} [{}] - {}",
                chrono::Local::now().format("%Y-%m-%d %H:%M:%S"),
                level,
                record.args()
            )
            .unwrap();
        }
    }

    fn flush(&self) {
        let mut writer = self.writer.lock();
        writer.flush().unwrap();
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/main.rs:

//-----------------------------------------------------------------------------
// OmniOrchestrator - A distributed system for managing and orchestrating
//-----------------------------------------------------------------------------
// Maintained by: Tristan J. Poland, Maxine Deandrade, Caznix, Haywood Spartian
// and the OmniCloud community.
//-----------------------------------------------------------------------------
// This is the entry point for the OmniOrchestrator server application.
// It is responsible of managing the entirity of the OmniCloud platform
// and its various components, including the database, API, and cluster
// management. It also handles bootstrapping when a new platform is created
// and provides a load balanced API for interacting with the platform's
// various components.
//-----------------------------------------------------------------------------

mod api;
mod cluster;
mod config;
mod db;
mod leader;
mod logger;
mod state;

// Import Third-party crates
use anyhow::anyhow;
use anyhow::Result;
use colored::Colorize;
use env_logger::{Builder, Target};
use lazy_static::lazy_static;
use reqwest::Client;
use rocket::Build;
use rocket::Rocket;
use serde::{Deserialize, Serialize};
use sqlx::mysql::MySqlPool;
use std::fs::File;
use std::io::Write;
use std::time::Duration;
use std::{env, sync::Arc};
use tokio::sync::RwLock;

// Import other pieces of modules for use
use crate::cluster::{ClusterManager, NodeInfo};
use crate::config::ServerConfig;
use crate::config::SERVER_CONFIG;
use crate::leader::LeaderElection;
use crate::state::SharedState;
use api::*; // We import this so we can mount the various routes for different API versions

#[macro_use]
extern crate rocket;

/// Extension trait for mounting multiple routes to a Rocket instance
trait RocketExt {
    /// Mount multiple route groups at once to simplify route registration
    ///
    /// # Arguments
    ///
    /// * `routes` - A vector of path and route pairs to mount
    fn mount_routes(self, routes: Vec<(&'static str, Vec<rocket::Route>)>) -> Self;
}

impl RocketExt for Rocket<Build> {
    fn mount_routes(self, routes: Vec<(&'static str, Vec<rocket::Route>)>) -> Self {
        let mut rocket = self;
        for (path, routes) in routes {
            println!("Mounting routes at {}", path);
            rocket = rocket.mount(path, routes);
        }
        rocket
    }
}

/// Global singleton instance of the cluster manager
/// Manages node discovery and peer connections
lazy_static! {
    static ref CLUSTER_MANAGER: Arc<RwLock<ClusterManager>> = {
        let state = format!("{}:{}", SERVER_CONFIG.address, SERVER_CONFIG.port);

        let bind1 = &state;
        let bind = bind1.clone();
        let state = SharedState::new(bind.into());
        let shared_state = Arc::new(RwLock::new(state));
        Arc::new(RwLock::new(ClusterManager::new(shared_state)))
    };
}

/// Message format for cluster status API responses
#[derive(Debug, Serialize, Deserialize)]
struct ClusterStatusMessage {
    /// Current role of the node (leader/follower)
    node_roles: String,
    /// List of nodes in the cluster
    cluster_nodes: Vec<NodeInfo>,
}

/// Standard API response format for cluster operations
#[derive(Serialize, Deserialize)]
struct ApiResponse {
    /// Status of the operation ("ok" or "error")
    status: String,
    /// Response message containing cluster information
    message: ClusterStatusMessage,
}

impl ClusterManager {
    /// Discovers and connects to peer nodes in the cluster
    ///
    /// # Arguments
    ///
    /// * `config` - Server configuration containing instance information
    /// * `my_port` - Current node's port to avoid self-connection
    ///
    /// # Returns
    ///
    /// Result indicating success or failure of the discovery process
    pub async fn discover_peers(&self, config: &ServerConfig, my_port: u16) -> Result<()> {
        let client = Client::new();

        for instance in &config.instances {
            let string = format!("{:#?}", instance);
            println!("discovered: {}", string.blue().bold());
            if instance.port == my_port {
                continue;
            }

            let node_address: Arc<str> = format!("{}:{}", instance.address, instance.port).into();
            let node_uri = format!("{}", node_address);

            match self.connect_to_peer(&client, &node_uri.clone()).await {
                Ok(_) => log::info!("Successfully connected to peer: {}", node_uri),
                Err(e) => {
                    log::warn!("Failed to connect to peer: {} {}", node_uri, e);
                    self.remove_node(node_uri.into()).await;
                }
            }
        }

        Ok(())
    }

    /// Attempts to establish a connection with a peer node
    ///
    /// # Arguments
    ///
    /// * `client` - HTTP client for making requests
    /// * `node_address` - Address of the peer node
    ///
    /// # Returns
    ///
    /// Result indicating success or failure of the connection attempt
    async fn connect_to_peer(&self, client: &Client, node_address: &str) -> Result<()> {
        let health_url = format!("http://{}/health", node_address);
        let response = client
            .get(&health_url)
            .timeout(Duration::from_secs(5))
            .send()
            .await?;

        if response.status().is_success() {
            let port = node_address
                .split(':')
                .next_back()
                .unwrap_or("80")
                .parse::<u16>()
                .unwrap_or(80);

            let node_info = NodeInfo {
                id: node_address.into(),
                address: node_address.into(),
                port,
            };

            self.register_node(node_info).await;
            Ok(())
        } else {
            Err(anyhow!("Node health check failed"))
        }
    }
}

/// Health check endpoint to verify node status
///
/// # Returns
///
/// JSON response with basic health status
#[get("/health")]
async fn health_check() -> rocket::serde::json::Json<ApiResponse> {
    rocket::serde::json::Json(ApiResponse {
        status: "ok".to_string(),
        message: ClusterStatusMessage {
            node_roles: "unknown".to_string(),
            cluster_nodes: vec![],
        },
    })
}

/// Cluster status endpoint providing detailed information about the cluster
///
/// # Arguments
///
/// * `state` - Shared state containing leadership information
/// * `cluster` - Cluster manager containing node information
///
/// # Returns
///
/// JSON response with cluster status details
#[get("/cluster/status")]
async fn cluster_status(
    state: &rocket::State<Arc<RwLock<SharedState>>>,
    cluster: &rocket::State<Arc<RwLock<ClusterManager>>>,
) -> rocket::serde::json::Json<ApiResponse> {
    let state = state.read().await;
    let nodes = cluster.read().await;

    let response = ApiResponse {
        status: "ok".to_string(),
        message: ClusterStatusMessage {
            node_roles: if state.is_leader {
                "leader".to_string()
            } else {
                "follower".to_string()
            },
            cluster_nodes: nodes.get_nodes().await,
        },
    };

    rocket::serde::json::Json(response)
}

/// Main entry point for the OmniOrchestrator server
///
/// Initializes the server components in the following order:
/// 1. Server configuration and logging
/// 2. Database connection
/// 3. Schema verification and optional migration
/// 4. Cluster management and peer discovery
/// 5. Leader election
/// 6. API route mounting and server start
#[rocket::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let port = SERVER_CONFIG.port;
    println!("Starting server on port {}", port);
    env::set_var("RUST_LOG", "trace");

    // Setup logging
    let file = File::create(format!("cluster-{}.log", port))?;
    Builder::new()
        .target(Target::Pipe(Box::new(file)))
        .filter_level(log::LevelFilter::Info)
        .format(|buf, record| {
            let style = buf.style();
            // Get default style
            let style = buf.default_level_style(record.level());
            writeln!(
                buf,
                "{}: {}",
                record.level(),
                style.value(format!("{}", record.args()))
            )
        })
        .init();

    // Initialize database pool
    println!("Connecting to database...");
    let database_url = env::var("DATABASE_URL")
        .unwrap_or_else(|_| "mysql://root:root@localhost:4001/omni".to_string());

    println!("Database URL: {}", database_url);
    println!("Initializing database connection pool...");
    let pool = MySqlPool::connect(&database_url)
        .await
        .expect("Failed to connect to MySQL database");

    // Initialize metadata system properly with mutex protection
    println!("Initializing metadata system...");
    db::v1::queries::metadata::initialize_metadata_system(&pool).await?;

    // Check database schema version and update if necessary
    let target_version = "1";
    let current_version = db::v1::queries::metadata::get_meta_value(&pool, "omni_schema_version")
        .await
        .unwrap_or_else(|_| "0".to_string());

    if current_version != target_version {
        println!("Current schema version: {}", current_version);
        println!("Target schema version: {}", target_version);
        println!("Type 'confirm' to update schema version:");

        let mut input = String::new();
        std::io::stdin().read_line(&mut input)?;

        if input.trim() == "confirm" {
            // Initialize database schema
            println!("Initializing database schema...");
            match db::init_schema(1, &pool).await {
                Ok(_) => {
                    println!("Database schema initialized");
                    db::v1::queries::metadata::set_meta_value(
                        &pool,
                        "omni_schema_version",
                        target_version,
                    )
                    .await
                    .expect("Failed to set meta value")
                }
                Err(e) => println!("Failed to initialize database schema: {:?}", e),
            };

            // Initialize sample data for the schema
            println!("initializing sample data...");
            match db::sample_data(&pool).await {
                Ok(_) => println!("Sample data initialized"),
                Err(e) => println!("Failed to initialize sample data: {:?}", e),
            };
        } else {
            println!("Schema update cancelled");
            return Ok(());
        }
    }

    // Initialize node state and cluster management
    let node_id: Arc<str> =
        format!("{}:{}", SERVER_CONFIG.address.clone(), SERVER_CONFIG.port).into();
    let shared_state: Arc<RwLock<SharedState>> =
        Arc::new(RwLock::new(SharedState::new(node_id.clone())));

    // Start peer discovery in background task
    tokio::task::spawn({
        let cluster_manager = CLUSTER_MANAGER.clone();
        let server_config = SERVER_CONFIG.clone();
        async move {
            loop {
                if let Err(e) = cluster_manager
                    .read()
                    .await
                    .discover_peers(&server_config, port)
                    .await
                {
                    log::error!("Failed to discover peers: {e}");
                }
                tokio::time::sleep(tokio::time::Duration::from_millis(2000)).await;
            }
        }
    });

    // Initialize and start leader election
    let leader_election = LeaderElection::new(node_id, shared_state.clone());

    // Define routes to mount
    let routes = vec![("/", routes![health_check]), ("/api/v1", api::v1::routes())];

    // Build, configure and launch the Rocket server
    let _rocket = rocket::build()
        .configure(rocket::Config {
            port,
            address: std::net::IpAddr::V4(std::net::Ipv4Addr::new(0, 0, 0, 0)),
            ..Default::default()
        })
        .manage(pool) // Add database pool to Rocket's state
        .manage(shared_state)
        .manage(CLUSTER_MANAGER.clone())
        .mount_routes(routes)
        .launch()
        .await?;
    Ok(())
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/state.rs:

use std::sync::Arc;

use serde::{Deserialize, Serialize};
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SharedState {
    pub node_id: Arc<str>,
    pub is_leader: bool,
    pub cluster_size: usize,
    pub leader_id: Option<Arc<str>>,
}

impl SharedState {
    pub fn new(node_id: Arc<str>) -> Self {
        Self {
            node_id,
            is_leader: false,
            cluster_size: 1,
            leader_id: None,
        }
    }
}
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
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/cluster.rs:

use colored::Colorize;
use log::debug;
use serde::{Deserialize, Serialize};
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::RwLock;

use crate::state::SharedState;

/// Represents a node in the OmniOrchestrator cluster.
///
/// This structure contains all the necessary information to identify and
/// communicate with a specific node in the distributed system. Each node
/// is uniquely identified by its ID, and contains network location information.
///
/// # Fields
///
/// * `id` - Unique identifier for the node, typically in the format of "address:port"
/// * `port` - The port number that the node is listening on
/// * `address` - The network address of the node for communication
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct NodeInfo {
    /// Unique identifier for the node in the cluster
    pub id: Arc<str>,
    /// Port number the node is listening on
    pub port: u16,
    /// Network address of the node
    pub address: Arc<str>,
}

/// Central manager for cluster operations and node tracking.
///
/// The ClusterManager is responsible for maintaining the state of the entire
/// cluster, including tracking which nodes are currently active, managing node
/// registration and removal, and providing information about the cluster's
/// current composition.
///
/// It uses thread-safe data structures to allow concurrent access from multiple
/// parts of the application, particularly important in a distributed system where
/// node changes can happen at any time.
///
/// # Fields
///
/// * `state` - Shared state that includes information about the current node and cluster
/// * `nodes` - Thread-safe map of all known nodes in the cluster, indexed by their address
#[derive(Debug)]
pub struct ClusterManager {
    /// Shared state containing information about the current node and overall cluster
    pub state: Arc<RwLock<SharedState>>,
    /// Thread-safe map of all nodes in the cluster, keyed by node address
    pub nodes: Arc<RwLock<HashMap<Arc<str>, NodeInfo>>>,
}

impl ClusterManager {
    /// Creates a new instance of the ClusterManager.
    ///
    /// Initializes a new cluster manager with the provided shared state and
    /// an empty nodes map. This is typically called during application startup
    /// to establish the cluster management subsystem.
    ///
    /// # Arguments
    ///
    /// * `state` - Shared state containing information about the current node
    ///
    /// # Returns
    ///
    /// A new ClusterManager instance ready to track and manage cluster nodes
    pub fn new(state: Arc<RwLock<SharedState>>) -> Self {
        Self {
            state,
            nodes: Arc::new(RwLock::new(HashMap::new())),
        }
    }

    /// Registers a new node in the cluster.
    ///
    /// This method adds a node to the cluster's node registry if it doesn't already exist.
    /// After registration, it updates the shared state with the new cluster size.
    /// The method uses colorized output to make debugging in the console easier.
    ///
    /// # Arguments
    ///
    /// * `node` - Information about the node to register
    ///
    /// # Side Effects
    ///
    /// * Updates the internal nodes map if the node is new
    /// * Updates the cluster size in the shared state
    /// * Prints diagnostic information to console
    pub async fn register_node(&self, node: NodeInfo) {
        let node_uid = node.address.clone();
        println!(
            "{}{}",
            "CALLED REGISTER NODE FUNCTION WITH PARAMS OF:"
                .white()
                .on_red()
                .bold(),
            node_uid.green()
        );

        // Check if the node already exists in our registry
        if self.nodes.read().await.contains_key(&node_uid) {
            println!("WE ALREADY HAD THIS NODE");
            return;
        }

        // Add the node to our registry and get the new size
        let size = {
            let mut nodes = self.nodes.write().await;
            println!(
                "{}{}",
                "ADDING NODE".white().on_red().bold().underline(),
                node_uid
            );
            nodes.insert(node_uid, node);
            let size = nodes.len();
            println!("Current node map: {:?}", nodes);
            size
        };

        // Update the cluster size in the shared state
        let mut state = self.state.write().await;
        state.cluster_size = size;
    }

    /// Removes a node from the cluster.
    ///
    /// This method removes a node from the cluster's node registry if it exists.
    /// After removal, it updates the shared state with the new cluster size.
    /// The method includes debug logging to track node removal operations.
    ///
    /// # Arguments
    ///
    /// * `node_uid` - Unique identifier of the node to remove, typically its address
    ///
    /// # Side Effects
    ///
    /// * Updates the internal nodes map by removing the specified node
    /// * Updates the cluster size in the shared state
    /// * Logs diagnostic information about the removal operation
    pub async fn remove_node(&self, node_uid: Arc<str>) {
        debug!(
            "{}{}",
            "CALING REMOVE NODE FUNCTION WITH PARAMS OF:"
                .white()
                .on_green()
                .bold(),
            node_uid.green()
        );

        // First check if the node exists in our registry
        {
            let nodes_read = self.nodes.read().await;
            if !nodes_read.contains_key(&node_uid) {
                log::info!("Attempted to remove a node that does not exist");
                log::info!("Current nodes: {:?}", nodes_read);
                return;
            }
        }

        // Remove the node from our registry
        let mut nodes = self.nodes.write().await;
        log::info!("Removing node: {}", node_uid.white().on_green().bold());
        nodes.remove(&node_uid);

        // Update the cluster size in the shared state
        let mut state = self.state.write().await;
        state.cluster_size = nodes.len();
    }

    /// Retrieves a list of all known nodes in the cluster.
    ///
    /// This method provides a snapshot of all the nodes currently registered
    /// in the cluster manager. It's useful for operations that need to iterate
    /// over all nodes or display cluster status information.
    ///
    /// # Returns
    ///
    /// A vector containing information about all known nodes in the cluster
    pub async fn get_nodes(&self) -> Vec<NodeInfo> {
        let nodes = self.nodes.read().await;
        nodes.values().cloned().collect()
    }

    /// Retrieves a list of all known nodes plus the current node.
    ///
    /// This method provides a complete view of the cluster including the current node.
    /// It's particularly useful for operations that need a complete picture of the cluster,
    /// such as leader election or quorum calculations.
    ///
    /// # Returns
    ///
    /// A vector containing information about all nodes in the cluster, including the current node
    ///
    /// # Side Effects
    ///
    /// * Prints diagnostic information about the current node and known nodes to console
    pub async fn get_nodes_and_self(&self) -> Vec<NodeInfo> {
        let state = self.state.read().await;
        let nodes = self.nodes.read().await;

        // Collect all known nodes into a vector
        let mut all_nodes: Vec<NodeInfo> = nodes.values().cloned().collect();

        // Add the current node to the collection
        all_nodes.push(NodeInfo {
            id: format!("{}", state.node_id).into(),
            address: state.node_id.split(':').next().unwrap_or_default().into(),
            port: state
                .node_id
                .split(':')
                .nth(1)
                .unwrap_or_default()
                .parse()
                .unwrap_or(0),
        });

        // Print diagnostic information
        println!("Current node ID: {}", state.node_id);
        println!("Known nodes: {:?}", nodes);

        all_nodes
    }

    /// Checks if a specific node is currently active in the cluster.
    ///
    /// This method determines if a node is still considered active within the cluster
    /// by checking if it exists in the nodes registry. It's useful for operations that
    /// need to verify a node's presence before attempting to communicate with it.
    ///
    /// # Arguments
    ///
    /// * `node_uid` - Unique identifier of the node to check, typically its address
    ///
    /// # Returns
    ///
    /// `true` if the node is active in the cluster, `false` otherwise
    pub async fn is_node_alive(&self, node_uid: Arc<str>) -> bool {
        let nodes = self.nodes.read().await;
        nodes.contains_key(&node_uid)
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/config/mod.rs:

use lazy_static::lazy_static;
use serde::{Deserialize, Serialize};
use std::sync::Arc;

/// Configuration for the OmniOrchestrator server application.
///
/// This structure defines all the configurable parameters for the server,
/// including network settings and behavior options. It supports serialization
/// to and deserialization from JSON for persistent configuration.
///
/// The configuration can be loaded from a file or generated with default
/// values if no configuration file exists.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ServerConfig {
    /// The port number on which the server will listen
    pub port: u16,

    /// The IP address to which the server will bind
    pub address: String,

    /// Whether to apply syntax highlighting to SQL logs
    pub highlight_sql: bool,

    /// List of other server instances in the cluster
    pub instances: Vec<Instance>,
}

/// Represents an instance of the server in the cluster.
///
/// This structure contains the network location information for a server
/// instance that is part of the OmniOrchestrator cluster. It's used for
/// peer discovery and communication between cluster nodes.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Instance {
    /// The port number on which the instance is listening
    pub port: u16,

    /// The hostname or IP address of the instance
    pub address: String,
}

/// Default implementation for ServerConfig.
///
/// Provides reasonable default values for a server configuration to be
/// used when no custom configuration is provided or when initializing
/// a new configuration file.
impl Default for ServerConfig {
    fn default() -> Self {
        Self {
            port: 8000,
            address: "127.0.0.1".to_string(),
            highlight_sql: true,
            instances: vec![Instance {
                port: 8000,
                address: "example.com".to_string(),
            }],
        }
    }
}

/// Possible errors that can occur during configuration operations.
///
/// This enum represents the various error conditions that might arise
/// when reading from or writing to the configuration file.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum ConfigError {
    /// Indicates that the configuration file could not be found
    FileNotFound,

    /// Indicates that writing to the configuration file failed
    FailedToWrite,

    /// Indicates that parsing the configuration file content failed
    ParseError,
}

/// Global static reference to the server configuration.
///
/// This lazy_static provides thread-safe access to the server configuration
/// throughout the application. It is initialized when first accessed,
/// reading from the configuration file or creating default settings if
/// no configuration exists.
///
/// # Panics
///
/// Panics if the configuration cannot be read or written, which would
/// prevent the server from starting properly.
lazy_static! {
    pub static ref SERVER_CONFIG: Arc<ServerConfig> =
        Arc::new(ServerConfig::read().expect("Failed to initalize server config"));
}

impl ServerConfig {
    /// Reads the server configuration from the config file.
    ///
    /// Attempts to load the configuration from "config.json" in the current
    /// directory. If the file doesn't exist or can't be read, it creates a new
    /// configuration file with default values and returns those defaults.
    ///
    /// # Returns
    ///
    /// * `Ok(ServerConfig)` - Successfully loaded or created configuration
    /// * `Err(ConfigError)` - Failed to parse existing configuration
    ///
    /// # Error Handling
    ///
    /// - If the file doesn't exist, creates a default configuration
    /// - If the file exists but can't be parsed, returns a ParseError
    pub fn read() -> Result<Self, ConfigError> {
        let config_path = "config.json";
        let config_content = match std::fs::read_to_string(config_path) {
            Ok(content) => content,
            Err(_) => {
                // If file doesn't exist, create a default configuration
                Self::write_default().expect("Failed to write default config");
                return Ok(ServerConfig::default());
            }
        };

        // Parse the configuration from JSON
        let config: ServerConfig = match serde_json::from_str(&config_content) {
            Ok(config) => config,
            Err(_) => return Err(ConfigError::ParseError),
        };

        Ok(config)
    }

    /// Writes the current configuration to the config file.
    ///
    /// Serializes the configuration to JSON and writes it to "config.json"
    /// in the current directory. This allows configuration changes to persist
    /// across server restarts.
    ///
    /// # Returns
    ///
    /// * `Ok(())` - Successfully wrote configuration to file
    /// * `Err(ConfigError)` - Failed to serialize or write configuration
    ///
    /// # Error Handling
    ///
    /// - Returns ParseError if serialization to JSON fails
    /// - Returns FailedToWrite if writing to the file fails
    pub fn write(&self) -> Result<(), ConfigError> {
        let config_path = "config.json";

        // Serialize the configuration to pretty-printed JSON
        let config_content = match serde_json::to_string_pretty(&self) {
            Ok(content) => content,
            Err(_) => return Err(ConfigError::ParseError),
        };

        // Write the JSON to the configuration file
        match std::fs::write(config_path, config_content) {
            Ok(_) => Ok(()),
            Err(_) => Err(ConfigError::FailedToWrite),
        }
    }

    /// Creates and writes a default configuration to the config file.
    ///
    /// This is a convenience method that creates a ServerConfig with default
    /// values and writes it to the configuration file. It's typically used
    /// when no configuration file exists yet.
    ///
    /// # Returns
    ///
    /// * `Ok(())` - Successfully wrote default configuration to file
    /// * `Err(ConfigError)` - Failed to write default configuration
    pub fn write_default() -> Result<(), ConfigError> {
        let config = ServerConfig::default();
        config.write()
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/mod.rs:

pub mod utils;
pub mod v1;

use sqlx::{Acquire, MySql};
use syntect::{
    easy::HighlightLines,
    highlighting::{Style, ThemeSet},
    parsing::SyntaxSet,
    util::{as_24_bit_terminal_escaped, LinesWithEndings},
};
use utils::split_sql_statements;
pub use v1::tables;

pub async fn init_schema(version: i64, pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> {
    println!("Initializing schema version {}", version);

    // Load base schema
    let mut statements = split_sql_statements(include_str!("../../sql/db_init.sql"));

    // Add all versions up to the requested schema version
    for v in 1..=version {
        let version_file = format!("./sql/versions/V{}/up.sql", v);
        if let Ok(sql) = std::fs::read_to_string(version_file.clone()) {
            println!("Stepping up to version {} using {}", v, version_file);
            statements.extend(split_sql_statements(&sql));
        }
    }

    // let ps = SyntaxSet::load_defaults_newlines();
    // let ts = ThemeSet::load_defaults();
    // let theme = &ts.themes["base16-ocean.dark"];
    // let new_theme = theme.clone();
    // new_theme.settings.background.unwrap().a = 1;
    // let syntax = ps.find_syntax_by_extension("sql").unwrap();
    // let mut h = HighlightLines::new(syntax, &new_theme);
    // let statements_str = statements.join("\n");
    // for line in LinesWithEndings::from(statements_str.as_str()) {
    //     let ranges: Vec<(Style, &str)> = h.highlight_line(line, &ps).unwrap();
    //     let escaped = as_24_bit_terminal_escaped(&ranges[..], true);
    //     print!("{}", escaped);
    // }

    // Execute each statement separately
    for statement in statements {
        if !statement.trim().is_empty() {
            println!("Executing statement: {}", statement);
            sqlx::query(&statement).execute(pool).await?;
        }
    }

    Ok(())
}

pub async fn sample_data(pool: &sqlx::Pool<MySql>) -> Result<(), sqlx::Error> {
    let mut conn = pool.acquire().await?;
    let trans = conn.begin().await?;
    let statements = split_sql_statements(include_str!("../../sql/sample_data.sql"));

    // Execute each statement separately
    for statement in statements {
        if !statement.trim().is_empty() {
            println!("Executing statement: {}", statement);
            sqlx::query(&statement).execute(pool).await?;
        }
    }

    Ok(())
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/utils.rs:

/// Split SQL into individual statements while handling edge cases
pub fn split_sql_statements(sql: &str) -> Vec<String> {
    let mut statements = Vec::new();
    let mut current_statement = String::new();
    let mut in_string = false;
    let mut in_comment = false;
    let mut delimiter = ';';

    for line in sql.lines() {
        let trimmed = line.trim();

        // Skip empty lines
        if trimmed.is_empty() {
            continue;
        }

        // Handle DELIMITER changes (common in MySQL scripts)
        if trimmed.to_uppercase().starts_with("DELIMITER") {
            if let Some(new_delimiter) = trimmed.chars().nth(9) {
                delimiter = new_delimiter;
                continue;
            }
        }

        // Handle comments
        if trimmed.starts_with("--") || trimmed.starts_with("#") {
            continue;
        }

        if trimmed.starts_with("/*") {
            in_comment = true;
            continue;
        }

        if trimmed.ends_with("*/") {
            in_comment = false;
            continue;
        }

        if in_comment {
            continue;
        }

        // Add the line to current statement
        current_statement.push_str(line);
        current_statement.push('\n');

        // Check for statement termination
        let mut chars: Vec<char> = line.chars().collect();
        while let Some(c) = chars.pop() {
            if c == '"' || c == '\'' {
                in_string = !in_string;
            } else if c == delimiter && !in_string {
                // We found a statement terminator
                if !current_statement.trim().is_empty() {
                    statements.push(current_statement.trim().to_string());
                    current_statement.clear();
                }
                break;
            }
        }
    }

    // Add the last statement if it doesn't end with a delimiter
    if !current_statement.trim().is_empty() {
        statements.push(current_statement.trim().to_string());
    }

    statements
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/mod.rs:

pub mod queries;
pub mod tables;
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/app.rs:

use super::super::tables::App;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Retrieves a paginated list of applications from the database.
///
/// This function fetches a subset of applications based on pagination parameters,
/// ordering them by their ID in ascending order. Pagination helps manage large
/// datasets by retrieving only a specific "page" of results.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `page` - Zero-based page number (e.g., 0 for first page, 1 for second page)
/// * `per_page` - Number of records to fetch per page
///
/// # Returns
///
/// * `Ok(Vec<App>)` - Successfully retrieved list of applications
/// * `Err(anyhow::Error)` - Failed to fetch applications, with context
///
/// # Examples
///
/// ```
/// let apps = list_apps(&pool, 0, 10).await?; // Get first 10 apps
/// ```
pub async fn list_apps(pool: &Pool<MySql>, page: i64, per_page: i64) -> anyhow::Result<Vec<App>> {
    println!("Attempting to fetch apps from database...");

    let result = sqlx::query_as::<_, App>("SELECT * FROM apps ORDER BY id ASC LIMIT ? OFFSET ?")
        .bind(per_page)
        .bind(page * per_page)
        .fetch_all(pool)
        .await;

    match result {
        Ok(apps) => {
            println!("Successfully fetched {} apps", apps.len());
            Ok(apps)
        }
        Err(e) => {
            eprintln!("Error fetching apps: {:#?}", e);
            Err(anyhow::Error::new(e).context("Failed to fetch apps"))
        }
    }
}

/// Retrieves a specific application by its unique identifier.
///
/// This function fetches a single application record matching the provided ID.
/// It's typically used for retrieving detailed information about a specific application.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the application to retrieve
///
/// # Returns
///
/// * `Ok(App)` - Successfully retrieved application
/// * `Err(anyhow::Error)` - Failed to fetch application (including if not found)
///
/// # Error Handling
///
/// Returns an error if no application with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_app_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<App> {
    let app = sqlx::query_as::<_, App>("SELECT * FROM apps WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch app")?;

    Ok(app)
}

/// Retrieves all applications belonging to a specific organization.
///
/// This function fetches all applications associated with the provided organization ID,
/// ordered by creation date in descending order (newest first). It's typically used
/// to display all applications owned by an organization.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `org_id` - Organization identifier to filter applications by
///
/// # Returns
///
/// * `Ok(Vec<App>)` - Successfully retrieved list of applications for the organization
/// * `Err(anyhow::Error)` - Failed to fetch applications
///
/// # Note
///
/// This function will return an empty vector if the organization exists but has no applications.
pub async fn get_apps_by_org(pool: &Pool<MySql>, org_id: i64) -> anyhow::Result<Vec<App>> {
    let apps =
        sqlx::query_as::<_, App>("SELECT * FROM apps WHERE org_id = ? ORDER BY created_at DESC")
            .bind(org_id)
            .fetch_all(pool)
            .await
            .context("Failed to fetch org apps")?;

    Ok(apps)
}

/// Creates a new application in the database.
///
/// This function inserts a new application record with the provided parameters.
/// It handles both required fields (name, organization ID) and optional fields.
/// The application is created with maintenance mode disabled by default.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `name` - Name of the application
/// * `org_id` - Organization ID that the application belongs to
/// * `git_repo` - Optional URL of the Git repository for the application
/// * `git_branch` - Optional branch name in the Git repository
/// * `container_image_url` - Optional URL for a container image
/// * `region_id` - Optional ID of the deployment region
///
/// # Returns
///
/// * `Ok(App)` - Successfully created application, including database-assigned fields
/// * `Err(anyhow::Error)` - Failed to create application
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn create_app(
    pool: &Pool<MySql>,
    name: &str,
    org_id: i64,
    git_repo: Option<&str>,
    git_branch: Option<&str>,
    container_image_url: Option<&str>,
    region_id: Option<i64>,
) -> anyhow::Result<App> {
    // Begin transaction
    let mut tx = pool.begin().await?;

    // Define query to insert app with default maintenance_mode set to false
    let app = sqlx::query_as::<_, App>(
        r#"INSERT INTO apps (
            name, org_id, git_repo, git_branch, container_image_url, region_id, maintenance_mode
        ) VALUES (?, ?, ?, ?, ?, ?, false)"#,
    )
    // Bind required parameters
    .bind(name)
    .bind(org_id)
    // Bind optional parameters
    .bind(git_repo)
    .bind(git_branch)
    .bind(container_image_url)
    .bind(region_id)
    // Execute query and handle errors
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create app")?;

    // Commit transaction
    tx.commit().await?;

    // Return newly created app
    Ok(app)
}

/// Updates an existing application in the database.
///
/// This function modifies an application record with the provided parameters.
/// It uses a dynamic SQL query that only updates fields for which values are provided,
/// leaving other fields unchanged. The updated_at timestamp is always updated
/// to reflect the modification time.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the application to update
/// * `name` - Optional new name for the application
/// * `git_repo` - Optional new Git repository URL
/// * `git_branch` - Optional new Git branch
/// * `container_image_url` - Optional new container image URL
/// * `region_id` - Optional new region ID
/// * `maintenance_mode` - Optional new maintenance mode status
///
/// # Returns
///
/// * `Ok(App)` - Successfully updated application with all current values
/// * `Err(anyhow::Error)` - Failed to update application
///
/// # Dynamic Query Building
///
/// The function dynamically constructs the UPDATE SQL statement based on which
/// parameters have values. This ensures the query only updates the fields that
/// need to change, improving efficiency and reducing the risk of unintended changes.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn update_app(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    git_repo: Option<&str>,
    git_branch: Option<&str>,
    container_image_url: Option<&str>,
    region_id: Option<i64>,
    maintenance_mode: Option<bool>,
) -> anyhow::Result<App> {
    // Define which fields are being updated
    let update_fields = [
        (name.is_some(), "name = ?"),
        (git_repo.is_some(), "git_repo = ?"),
        (git_branch.is_some(), "git_branch = ?"),
        (container_image_url.is_some(), "container_image_url = ?"),
        (region_id.is_some(), "region_id = ?"),
        (maintenance_mode.is_some(), "maintenance_mode = ?"),
    ];

    // Build update query with only the fields that have values
    let field_clauses = update_fields
        .iter()
        .filter(|(has_value, _)| *has_value)
        .map(|(_, field)| format!(", {}", field))
        .collect::<String>();

    let query = format!(
        "UPDATE apps SET updated_at = CURRENT_TIMESTAMP{} WHERE id = ?",
        field_clauses
    );

    // Start binding parameters
    let mut db_query = sqlx::query_as::<_, App>(&query);

    // Bind string parameters
    if let Some(val) = name {
        db_query = db_query.bind(val);
    }
    if let Some(val) = git_repo {
        db_query = db_query.bind(val);
    }
    if let Some(val) = git_branch {
        db_query = db_query.bind(val);
    }
    if let Some(val) = container_image_url {
        db_query = db_query.bind(val);
    }

    // Bind numeric/boolean parameters
    if let Some(val) = region_id {
        db_query = db_query.bind(val);
    }
    if let Some(val) = maintenance_mode {
        db_query = db_query.bind(val);
    }

    // Bind the ID parameter
    db_query = db_query.bind(id);

    // Execute the query in a transaction
    let mut tx = pool.begin().await?;
    let app = db_query
        .fetch_one(&mut *tx)
        .await
        .context("Failed to update app")?;

    tx.commit().await?;
    Ok(app)
}

/// Deletes an application from the database.
///
/// This function permanently removes an application record with the specified ID.
/// The operation is performed within a transaction to ensure data consistency.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the application to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the application
/// * `Err(anyhow::Error)` - Failed to delete the application
///
/// # Warning
///
/// This operation is irreversible. Once an application is deleted, all associated
/// data that depends on the application's existence may become invalid.
///
/// # Note
///
/// This function does not verify if the application exists before attempting deletion.
/// If the application does not exist, the operation will still succeed (as far as SQL is concerned),
/// but no rows will be affected.
pub async fn delete_app(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM apps WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete app")?;

    tx.commit().await?;
    Ok(())
}

/// Sets the maintenance mode status for an application.
///
/// This function updates only the maintenance_mode field of an application,
/// making it a more efficient alternative to update_app when only this field
/// needs to change. When an application is in maintenance mode, it typically
/// displays a maintenance page to users instead of normal operation.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the application to update
/// * `maintenance_mode` - Whether maintenance mode should be enabled (true) or disabled (false)
///
/// # Returns
///
/// * `Ok(App)` - Successfully updated application with the new maintenance mode status
/// * `Err(anyhow::Error)` - Failed to update maintenance mode
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn set_maintenance_mode(
    pool: &Pool<MySql>,
    id: i64,
    maintenance_mode: bool,
) -> anyhow::Result<App> {
    let mut tx = pool.begin().await?;

    let app = sqlx::query_as::<_, App>(
        "UPDATE apps SET maintenance_mode = ?, updated_at = CURRENT_TIMESTAMP WHERE id = ?",
    )
    .bind(maintenance_mode)
    .bind(id)
    .fetch_one(&mut *tx)
    .await
    .context(format!("Failed to update app {} maintenance mode", id))?;

    tx.commit().await?;
    Ok(app)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/audit_log.rs:

use super::super::tables::AuditLog;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Creates a new audit log entry in the system.
///
/// This function records an action performed within the system, tracking who
/// performed the action, what organization they belong to, what action was
/// performed, on what type of resource, and which specific resource was affected.
/// It serves as a critical component for maintaining accountability and tracking
/// system changes.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Optional ID of the user who performed the action (None for system actions)
/// * `org_id` - Optional ID of the organization in which the action occurred
/// * `action` - Description of the action performed (e.g., "create", "update", "delete")
/// * `resource_type` - Type of resource affected (e.g., "app", "deployment", "user")
/// * `resource_id` - Optional identifier of the specific resource affected
///
/// # Returns
///
/// * `Ok(AuditLog)` - Successfully created audit log entry with all database-assigned fields
/// * `Err(anyhow::Error)` - Failed to create the audit log entry
///
/// # Examples
///
/// ```
/// // Log a user creating an application
/// create_audit_log(
///     &pool,
///     Some(user_id),
///     Some(org_id),
///     "create",
///     "app",
///     Some(app_id.to_string())
/// ).await?;
///
/// // Log a system maintenance action
/// create_audit_log(
///     &pool,
///     None,
///     None,
///     "maintenance",
///     "system",
///     None
/// ).await?;
/// ```
pub async fn create_audit_log(
    pool: &Pool<MySql>,
    user_id: Option<i64>,
    org_id: Option<i64>,
    action: &str,
    resource_type: &str,
    resource_id: Option<String>,
) -> anyhow::Result<AuditLog> {
    let audit_log = sqlx::query_as::<_, AuditLog>(
        r#"
            INSERT INTO audit_logs (
            user_id, org_id, action, resource_type, resource_id
            ) VALUES (?, ?, ?, ?, ?)
        "#,
    )
    .bind(user_id)
    .bind(org_id)
    .bind(action)
    .bind(resource_type)
    .bind(resource_id)
    .fetch_one(pool)
    .await
    .context("Failed to create audit log")?;

    Ok(audit_log)
}

/// Retrieves a paginated list of audit logs ordered by creation time.
///
/// This function fetches audit logs with pagination support, allowing for
/// efficient browsing through potentially large numbers of log entries.
/// The most recent logs are returned first.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `limit` - Maximum number of logs to retrieve in this page
/// * `page` - Zero-based page offset (e.g., 0 for first page, 1 for second page)
///
/// # Returns
///
/// * `Ok(Vec<AuditLog>)` - Successfully retrieved audit logs for the requested page
/// * `Err(anyhow::Error)` - Failed to fetch the audit logs
///
/// # Pagination
///
/// The function calculates the appropriate OFFSET based on the page and limit values.
/// For example, with a limit of 10:
/// - page 0 → entries 0-9
/// - page 1 → entries 10-19
/// - page 2 → entries 20-29
///
/// # Notes
///
/// The page parameter in this function represents the page number, not the offset value.
/// The actual offset is calculated internally as `page * limit`.
pub async fn list_audit_logs_paginated(
    pool: &Pool<MySql>,
    limit: i64,
    page: i64,
) -> anyhow::Result<Vec<AuditLog>> {
    let audit_logs = sqlx::query_as::<_, AuditLog>(
        r#"
            SELECT * FROM audit_logs 
            ORDER BY created_at DESC 
            LIMIT ? OFFSET ?
        "#,
    )
    .bind(limit)
    .bind(page)
    .fetch_all(pool)
    .await
    .context("Failed to fetch audit logs")?;

    Ok(audit_logs)
}

/// Retrieves audit logs for a specific resource.
///
/// This function fetches audit logs related to a particular resource, identified
/// by its type and ID. This is useful for viewing the history of actions performed
/// on a specific entity in the system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `resource_type` - Type of resource to filter by (e.g., "app", "deployment")
/// * `resource_id` - Identifier of the specific resource to get logs for
/// * `limit` - Maximum number of logs to retrieve
///
/// # Returns
///
/// * `Ok(Vec<AuditLog>)` - Successfully retrieved audit logs for the resource
/// * `Err(anyhow::Error)` - Failed to fetch the resource audit logs
///
/// # Ordering
///
/// Results are ordered by creation time in descending order, so the most
/// recent actions appear first in the returned list.
///
/// # Example
///
/// ```
/// // Get the most recent 20 actions on an application
/// let app_history = get_audit_logs_by_resource(
///     &pool,
///     "app",
///     &app_id.to_string(),
///     20
/// ).await?;
/// ```
pub async fn get_audit_logs_by_resource(
    pool: &Pool<MySql>,
    resource_type: &str,
    resource_id: &str,
    limit: i64,
) -> anyhow::Result<Vec<AuditLog>> {
    let audit_logs = sqlx::query_as::<_, AuditLog>(
        r#"
            SELECT * FROM audit_logs 
            WHERE resource_type = ? AND resource_id = ?
            ORDER BY created_at DESC 
            LIMIT ?
        "#,
    )
    .bind(resource_type)
    .bind(resource_id)
    .bind(limit)
    .fetch_all(pool)
    .await
    .context("Failed to fetch resource audit logs")?;

    Ok(audit_logs)
}

/// Retrieves audit logs for actions performed by a specific user.
///
/// This function fetches audit logs for activities carried out by a particular user,
/// identified by their user ID. This is useful for monitoring user activities,
/// security auditing, or providing users with a history of their actions.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Unique identifier of the user whose logs to retrieve
/// * `limit` - Maximum number of logs to retrieve
///
/// # Returns
///
/// * `Ok(Vec<AuditLog>)` - Successfully retrieved audit logs for the user
/// * `Err(anyhow::Error)` - Failed to fetch the user audit logs
///
/// # Use Cases
///
/// Common use cases for this function include:
/// - Security monitoring for suspicious user activity
/// - User activity history displays in admin interfaces
/// - Accountability tracking for administrative actions
/// - Providing users with a history of their own actions in the system
///
/// # Ordering
///
/// Results are ordered by creation time in descending order, so the most
/// recent actions appear first in the returned list.
pub async fn get_user_audit_logs(
    pool: &Pool<MySql>,
    user_id: i64,
    limit: i64,
) -> anyhow::Result<Vec<AuditLog>> {
    let audit_logs = sqlx::query_as::<_, AuditLog>(
        r#"
            SELECT * FROM audit_logs 
            WHERE user_id = ?
            ORDER BY created_at DESC 
            LIMIT ?
        "#,
    )
    .bind(user_id)
    .bind(limit)
    .fetch_all(pool)
    .await
    .context("Failed to fetch user audit logs")?;

    Ok(audit_logs)
}

/// Retrieves audit logs for actions within a specific organization.
///
/// This function fetches audit logs for all activities that occurred within
/// a particular organization, identified by its organization ID. This is useful
/// for organizational-level auditing, compliance reporting, and activity monitoring.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `org_id` - Unique identifier of the organization whose logs to retrieve
/// * `limit` - Maximum number of logs to retrieve
///
/// # Returns
///
/// * `Ok(Vec<AuditLog>)` - Successfully retrieved audit logs for the organization
/// * `Err(anyhow::Error)` - Failed to fetch the organization audit logs
///
/// # Use Cases
///
/// Common use cases for this function include:
/// - Compliance reporting for organization activities
/// - Administrative oversight of organization-wide actions
/// - Organizational security auditing
/// - Activity dashboards for organization managers
///
/// # Ordering
///
/// Results are ordered by creation time in descending order, so the most
/// recent actions appear first in the returned list.
///
/// # Note
///
/// This function retrieves all actions associated with the organization,
/// regardless of which user performed them. This includes system actions
/// that affect the organization but weren't initiated by a specific user.
pub async fn get_org_audit_logs(
    pool: &Pool<MySql>,
    org_id: i64,
    limit: i64,
) -> anyhow::Result<Vec<AuditLog>> {
    let audit_logs = sqlx::query_as::<_, AuditLog>(
        r#"
            SELECT * FROM audit_logs 
            WHERE org_id = ?
            ORDER BY created_at DESC 
            LIMIT ?
        "#,
    )
    .bind(org_id)
    .bind(limit)
    .fetch_all(pool)
    .await
    .context("Failed to fetch organization audit logs")?;

    Ok(audit_logs)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/build.rs:

use super::super::tables::Build;
use anyhow::Context;
use sqlx::{FromRow, MySql, Pool};

/// Retrieves a paginated list of all builds in the system.
///
/// This function fetches builds with pagination support, ordering them by ID
/// in ascending order (oldest first). It provides a way to browse through
/// potentially large numbers of build records without loading them all at once.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `per_page` - Number of builds to return per page
/// * `page` - Zero-based page number (e.g., 0 for first page, 1 for second page)
///
/// # Returns
///
/// * `Ok(Vec<Build>)` - Successfully retrieved list of builds for the requested page
/// * `Err(anyhow::Error)` - Failed to fetch builds
///
/// # Pagination
///
/// The function calculates the appropriate OFFSET as `page * per_page`.
/// For example, with per_page = 10:
/// - page 0 → entries 0-9
/// - page 1 → entries 10-19
/// - page 2 → entries 20-29
pub async fn list_builds_paginated(
    pool: &Pool<MySql>,
    per_page: i64,
    page: i64,
) -> anyhow::Result<Vec<Build>> {
    let builds =
        sqlx::query_as::<_, Build>("SELECT * FROM builds ORDER BY id ASC LIMIT ? OFFSET ?")
            .bind(per_page)
            .bind(page)
            .fetch_all(pool)
            .await
            .context("Failed to fetch builds")?;

    Ok(builds)
}

/// Retrieves a paginated list of builds for a specific application.
///
/// This function fetches builds associated with a particular application,
/// with pagination support. Results are ordered by build ID in ascending order
/// (oldest first). This is useful for viewing the build history of a specific app.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose builds to retrieve
/// * `per_page` - Number of builds to return per page
/// * `offset` - Number of builds to skip (for pagination)
///
/// # Returns
///
/// * `Ok(Vec<Build>)` - Successfully retrieved list of builds for the application
/// * `Err(anyhow::Error)` - Failed to fetch builds
///
/// # Note
///
/// Unlike `list_builds_paginated`, this function uses a direct offset value
/// rather than calculating it from a page number. The caller must calculate
/// the appropriate offset based on their pagination scheme (typically `page * per_page`).
pub async fn list_builds_for_app_paginated(
    pool: &Pool<MySql>,
    app_id: i64,
    per_page: i64,
    offset: i64,
) -> anyhow::Result<Vec<Build>> {
    let builds = sqlx::query_as::<_, Build>(
        "SELECT * FROM builds WHERE app_id = ? ORDER BY id ASC LIMIT ? OFFSET ?",
    )
    .bind(app_id)
    .bind(per_page)
    .bind(offset)
    .fetch_all(pool)
    .await
    .context("Failed to fetch builds")?;

    Ok(builds)
}

/// Retrieves a specific build by its unique identifier.
///
/// This function fetches detailed information about a single build record.
/// It's typically used when specific build details are needed, such as
/// viewing build logs or checking build status.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to retrieve
///
/// # Returns
///
/// * `Ok(Build)` - Successfully retrieved build information
/// * `Err(anyhow::Error)` - Failed to fetch build (including if not found)
///
/// # Error Handling
///
/// Returns an error if no build with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_build_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Build> {
    let build = sqlx::query_as::<_, Build>("SELECT * FROM builds WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch build")?;

    Ok(build)
}

/// Creates a new build record in the database.
///
/// This function inserts a new build entry with the provided parameters.
/// It's typically called when a new build process is initiated for an application.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Identifier of the application this build belongs to
/// * `git_commit` - Git commit hash or identifier for this build
/// * `git_branch` - Git branch name used for this build
/// * `git_repo` - Git repository URL or identifier
/// * `status` - Initial status of the build (e.g., "pending", "in_progress")
/// * `build_log` - Initial build log content (may be empty or contain setup information)
///
/// # Returns
///
/// * `Ok(Vec<Build>)` - Successfully created build record(s)
/// * `Err(anyhow::Error)` - Failed to create build record
///
/// # Note
///
/// The function returns a vector of builds, which is unusual for a creation operation
/// that typically returns a single record. This may be due to specific implementation
/// requirements or to accommodate batch creation scenarios.
///
/// # Important
///
/// This function doesn't take a transaction parameter, so it commits changes
/// immediately. For operations that need to be part of a larger transaction,
/// consider enhancing this function to accept a transaction parameter.
pub async fn create_build(
    pool: &Pool<MySql>,
    app_id: i64,
    git_commit: &str,
    git_branch: &str,
    git_repo: &str,
    status: &str,
    build_log: &str,
) -> anyhow::Result<Vec<Build>> {
    let builds = sqlx::query_as::<_, Build>(
        "INSERT INTO builds (app_id, git_commit, git_branch, git_repo, status, build_log) VALUES (?, ?, ?, ?, ?, ?)"
    )
    .bind(app_id)
    .bind(git_commit)
    .bind(git_branch)
    .bind(git_repo)
    .bind(status)
    .bind(build_log)
    .fetch_all(pool)
    .await
    .context("Failed to update build")?;

    Ok(builds)
}

/// Updates an existing build record with new status and log information.
///
/// This function modifies a build record to reflect the current state of the
/// build process. It's typically called during or after a build process to
/// update its status and append to the build log.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to update
/// * `status` - New status of the build (e.g., "success", "failed", "in_progress")
/// * `build_log` - Updated build log content
///
/// # Returns
///
/// * `Ok(Build)` - Successfully updated build record
/// * `Err(anyhow::Error)` - Failed to update build
///
/// # Use Cases
///
/// Common use cases for this function include:
/// - Updating build status as it progresses through different stages
/// - Appending build output to the log as it becomes available
/// - Marking a build as complete with its final status
///
/// # Note
///
/// This function replaces the entire build log content rather than appending to it.
/// If incremental updates are needed, the caller should fetch the current log,
/// append to it, and then pass the complete updated log to this function.
pub async fn update_build(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    build_log: &str,
) -> anyhow::Result<Build> {
    let build =
        sqlx::query_as::<_, Build>("UPDATE builds SET status = ?, build_log = ? WHERE id = ?")
            .bind(status)
            .bind(build_log)
            .bind(id)
            .fetch_one(pool)
            .await
            .context("Failed to update build")?;

    Ok(build)
}

/// Deletes a specific build record from the database.
///
/// This function permanently removes a build record identified by its ID.
/// It's typically used for cleanup operations or when a build was created erroneously.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the build
/// * `Err(anyhow::Error)` - Failed to delete the build
///
/// # Warning
///
/// This operation is irreversible. Once a build is deleted, all associated
/// information including build logs and status history is permanently lost.
///
/// # Note
///
/// This function does not verify if the build exists before attempting deletion.
/// If the build does not exist, the operation will still succeed (as far as SQL is concerned),
/// but no rows will be affected.
pub async fn delete_build(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    sqlx::query("DELETE FROM builds WHERE id = ?")
        .bind(id)
        .execute(pool)
        .await
        .context("Failed to delete build")?;

    Ok(())
}

/// Deletes all build records associated with a specific application.
///
/// This function permanently removes all build records for a given application.
/// It's typically used when an application is being deleted, or when a complete
/// build history reset is desired.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose builds should be deleted
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the builds for the application
/// * `Err(anyhow::Error)` - Failed to delete the builds
///
/// # Warning
///
/// This operation is irreversible and bulk in nature. It will delete all build
/// records for the specified application without any additional confirmation.
/// Use with caution, especially in production environments.
///
/// # Use Cases
///
/// Common scenarios for using this function include:
/// - Application deletion (cleanup of associated data)
/// - Build history purging for storage optimization
/// - Resetting an application's build history before migration or major changes
///
/// # Note
///
/// If the application has no builds, this operation will succeed but affect zero rows.
pub async fn delete_builds_for_app(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<()> {
    sqlx::query("DELETE FROM builds WHERE app_id = ?")
        .bind(app_id)
        .execute(pool)
        .await
        .context("Failed to delete builds for app")?;

    Ok(())
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/deployment.rs:

use super::super::tables::{Build, Deployment};
use anyhow::Context;
use chrono::{DateTime, Utc};
use sqlx::{FromRow, MySql, Pool};

//=============================================================================
// Build Operations
//=============================================================================

/// Retrieves all builds for a specific application, ordered by creation time.
///
/// This function fetches the complete build history for an application, with
/// the most recent builds first. It's useful for displaying the build timeline
/// and history of an application.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose builds to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Build>)` - Successfully retrieved list of builds for the application
/// * `Err(anyhow::Error)` - Failed to fetch builds
///
/// # Note
///
/// This function returns all builds without pagination. For applications with
/// a large number of builds, consider using `get_app_builds` which supports
/// pagination.
pub async fn list_builds(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Build>> {
    let builds = sqlx::query_as::<_, Build>(
        "SELECT * FROM builds WHERE app_id = ? ORDER BY created_at DESC",
    )
    .bind(app_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch builds")?;

    Ok(builds)
}

/// Retrieves a specific build by its unique identifier.
///
/// This function fetches detailed information about a single build record.
/// It's typically used when detailed build information is needed, such as
/// for displaying build details or for triggering a deployment based on a build.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to retrieve
///
/// # Returns
///
/// * `Ok(Build)` - Successfully retrieved build information
/// * `Err(anyhow::Error)` - Failed to fetch build (including if not found)
///
/// # Error Handling
///
/// Returns an error if no build with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_build_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Build> {
    let build = sqlx::query_as::<_, Build>("SELECT * FROM builds WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch build")?;

    Ok(build)
}

/// Creates a new build record for an application.
///
/// This function initiates a build process by creating a build record in the database.
/// The build starts in a 'pending' status and can be updated as the build process progresses.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Identifier of the application this build belongs to
/// * `source_version` - Optional source version identifier (e.g., git commit hash or tag)
///
/// # Returns
///
/// * `Ok(Build)` - Successfully created build record
/// * `Err(anyhow::Error)` - Failed to create build record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn create_build(
    pool: &Pool<MySql>,
    app_id: i64,
    source_version: Option<&str>,
) -> anyhow::Result<Build> {
    let mut tx = pool.begin().await?;

    let build = sqlx::query_as::<_, Build>(
        "INSERT INTO builds (app_id, source_version, status) VALUES (?, ?, 'pending')",
    )
    .bind(app_id)
    .bind(source_version)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create build")?;

    tx.commit().await?;
    Ok(build)
}

/// Updates the status and timing information of an existing build.
///
/// This function modifies a build record to reflect its current state and progress.
/// It's typically called during the build lifecycle to update status from 'pending'
/// to 'in_progress' to 'succeeded' or 'failed', along with appropriate timestamps.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to update
/// * `status` - New status of the build (e.g., 'pending', 'in_progress', 'succeeded', 'failed')
/// * `started_at` - Optional timestamp when the build process started
/// * `completed_at` - Optional timestamp when the build process completed
///
/// # Returns
///
/// * `Ok(Build)` - Successfully updated build record
/// * `Err(anyhow::Error)` - Failed to update build
///
/// # Status Lifecycle
///
/// A typical build status lifecycle might be:
/// 1. 'pending' - Build is queued but not yet started
/// 2. 'in_progress' - Build process has begun (set started_at)
/// 3. 'succeeded' or 'failed' - Build has completed (set completed_at)
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn update_build_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    started_at: Option<DateTime<Utc>>,
    completed_at: Option<DateTime<Utc>>,
) -> anyhow::Result<Build> {
    let mut tx = pool.begin().await?;

    let build = sqlx::query_as::<_, Build>(
        r#"UPDATE builds 
        SET status = ?, started_at = ?, completed_at = ?
        WHERE id = ?"#,
    )
    .bind(status)
    .bind(started_at)
    .bind(completed_at)
    .bind(id)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to update build status")?;

    tx.commit().await?;
    Ok(build)
}

/// Retrieves the most recent successful build for an application.
///
/// This function finds the latest build with a 'succeeded' status for a given application.
/// It's commonly used for initiating deployments or for reporting the latest successful build.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application
///
/// # Returns
///
/// * `Ok(Build)` - Successfully retrieved the latest successful build
/// * `Err(anyhow::Error)` - Failed to fetch build or no successful build exists
///
/// # Error Handling
///
/// Returns an error if no successful builds exist for the application or
/// if a database error occurs during the query execution.
///
/// # Use Cases
///
/// Common use cases include:
/// - Determining what to deploy when a user requests "deploy latest build"
/// - Showing the latest valid build in the application dashboard
/// - Computing time since last successful build for metrics
pub async fn get_latest_successful_build(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Build> {
    let build = sqlx::query_as::<_, Build>(
        r#"SELECT * FROM builds 
        WHERE app_id = ? AND status = 'succeeded'
        ORDER BY created_at DESC LIMIT 1"#,
    )
    .bind(app_id)
    .fetch_one(pool)
    .await
    .context("Failed to fetch latest successful build")?;

    Ok(build)
}

/// Deletes a specific build from the database.
///
/// This function permanently removes a build record and should be used with caution.
/// It's typically used for cleanup operations or removing invalid builds.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the build to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the build
/// * `Err(anyhow::Error)` - Failed to delete the build
///
/// # Warning
///
/// This operation is irreversible. Consider the implications before deleting builds,
/// especially if they're referenced by deployments or other records.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_build(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM builds WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete build")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves a paginated list of builds for a specific application.
///
/// This function fetches builds associated with a particular application,
/// with pagination support. Results are ordered by creation time in descending order
/// (newest first).
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose builds to retrieve
/// * `limit` - Maximum number of builds to return
/// * `offset` - Number of builds to skip (for pagination)
///
/// # Returns
///
/// * `Ok(Vec<Build>)` - Successfully retrieved paginated list of builds
/// * `Err(anyhow::Error)` - Failed to fetch builds
///
/// # Pagination
///
/// The offset-based pagination works as follows:
/// - First page: offset=0, limit=N
/// - Second page: offset=N, limit=N
/// - Third page: offset=2*N, limit=N
///
/// # Use Cases
///
/// This function is preferred over `list_builds` when dealing with applications
/// that have a large number of builds, as it allows for efficient pagination.
pub async fn get_app_builds(
    pool: &Pool<MySql>,
    app_id: i64,
    limit: i64,
    offset: i64,
) -> anyhow::Result<Vec<Build>> {
    let builds = sqlx::query_as::<_, Build>(
        r#"SELECT * FROM builds 
        WHERE app_id = ?
        ORDER BY created_at DESC
        LIMIT ? OFFSET ?"#,
    )
    .bind(app_id)
    .bind(limit)
    .bind(offset)
    .fetch_all(pool)
    .await
    .context("Failed to fetch app builds")?;

    Ok(builds)
}

//=============================================================================
// Deployment Operations
//=============================================================================

/// Retrieves all deployments for a specific application, ordered by creation time.
///
/// This function fetches the complete deployment history for an application,
/// with the most recent deployments first. It's useful for displaying the
/// deployment timeline and history of an application.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose deployments to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Deployment>)` - Successfully retrieved list of deployments
/// * `Err(anyhow::Error)` - Failed to fetch deployments
///
/// # Note
///
/// This function returns all deployments without pagination. For applications with
/// a large number of deployments, consider using `get_app_deployments` which
/// supports pagination.
pub async fn list_deployments(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Deployment>> {
    let deployments = sqlx::query_as::<_, Deployment>(
        "SELECT * FROM deployments WHERE app_id = ? ORDER BY created_at DESC",
    )
    .bind(app_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch deployments")?;

    Ok(deployments)
}

/// Retrieves a specific deployment by its unique identifier.
///
/// This function fetches detailed information about a single deployment record.
/// It's typically used when detailed deployment information is needed, such as
/// for displaying deployment details or checking deployment status.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the deployment to retrieve
///
/// # Returns
///
/// * `Ok(Deployment)` - Successfully retrieved deployment information
/// * `Err(anyhow::Error)` - Failed to fetch deployment (including if not found)
///
/// # Error Handling
///
/// Returns an error if no deployment with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_deployment_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Deployment> {
    let deployment = sqlx::query_as::<_, Deployment>("SELECT * FROM deployments WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch deployment")?;

    Ok(deployment)
}

/// Creates a new deployment record for an application based on a specific build.
///
/// This function initiates a deployment process by creating a deployment record
/// in the database. The deployment starts in a 'pending' status and can be
/// updated as the deployment process progresses.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Identifier of the application this deployment belongs to
/// * `build_id` - Identifier of the build to deploy
///
/// # Returns
///
/// * `Ok(Deployment)` - Successfully created deployment record
/// * `Err(anyhow::Error)` - Failed to create deployment record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Relationships
///
/// Each deployment is associated with:
/// - An application (app_id)
/// - A specific build (build_id) that is being deployed
///
/// This allows tracking which version of the application is deployed and when.
pub async fn create_deployment(
    pool: &Pool<MySql>,
    app_id: i64,
    build_id: i64,
) -> anyhow::Result<Deployment> {
    let mut tx = pool.begin().await?;

    let deployment = sqlx::query_as::<_, Deployment>(
        "INSERT INTO deployments (app_id, build_id, status) VALUES (?, ?, 'pending')",
    )
    .bind(app_id)
    .bind(build_id)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create deployment")?;

    tx.commit().await?;
    Ok(deployment)
}

/// Updates the status and timing information of an existing deployment.
///
/// This function modifies a deployment record to reflect its current state and progress.
/// It's typically called during the deployment lifecycle to update status from 'pending'
/// to 'in_progress' to 'deployed' or 'failed', along with appropriate timestamps.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the deployment to update
/// * `status` - New status of the deployment (e.g., 'pending', 'in_progress', 'deployed', 'failed')
/// * `started_at` - Optional timestamp when the deployment process started
/// * `completed_at` - Optional timestamp when the deployment process completed
///
/// # Returns
///
/// * `Ok(Deployment)` - Successfully updated deployment record
/// * `Err(anyhow::Error)` - Failed to update deployment
///
/// # Status Lifecycle
///
/// A typical deployment status lifecycle might be:
/// 1. 'pending' - Deployment is queued but not yet started
/// 2. 'in_progress' - Deployment process has begun (set started_at)
/// 3. 'deployed' or 'failed' - Deployment has completed (set completed_at)
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn update_deployment_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    started_at: Option<DateTime<Utc>>,
    completed_at: Option<DateTime<Utc>>,
) -> anyhow::Result<Deployment> {
    let mut tx = pool.begin().await?;

    let deployment = sqlx::query_as::<_, Deployment>(
        r#"UPDATE deployments 
        SET status = ?, started_at = ?, completed_at = ?
        WHERE id = ?"#,
    )
    .bind(status)
    .bind(started_at)
    .bind(completed_at)
    .bind(id)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to update deployment status")?;

    tx.commit().await?;
    Ok(deployment)
}

/// Retrieves the most recent deployment for an application.
///
/// This function finds the latest deployment for a given application, regardless
/// of its status. It's commonly used for checking the current deployment status
/// or for display in application dashboards.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application
///
/// # Returns
///
/// * `Ok(Deployment)` - Successfully retrieved the latest deployment
/// * `Err(anyhow::Error)` - Failed to fetch deployment or no deployments exist
///
/// # Error Handling
///
/// Returns an error if no deployments exist for the application or
/// if a database error occurs during the query execution.
///
/// # Use Cases
///
/// Common use cases include:
/// - Showing the current deployment status in application dashboards
/// - Determining if a deployment is in progress
/// - Computing time since last deployment for metrics
pub async fn get_latest_deployment(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Deployment> {
    let deployment = sqlx::query_as::<_, Deployment>(
        r#"SELECT * FROM deployments 
        WHERE app_id = ? 
        ORDER BY created_at DESC 
        LIMIT 1"#,
    )
    .bind(app_id)
    .fetch_one(pool)
    .await
    .context("Failed to fetch latest deployment")?;

    Ok(deployment)
}

/// Retrieves successful deployments for a specific application.
///
/// This function fetches deployments with 'deployed' status for a given application,
/// limited to a specified number and ordered by creation time (newest first).
/// It's useful for displaying deployment history or for rollback operations.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application
/// * `limit` - Maximum number of successful deployments to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Deployment>)` - Successfully retrieved list of deployments
/// * `Err(anyhow::Error)` - Failed to fetch deployments
///
/// # Use Cases
///
/// Common use cases include:
/// - Providing a list of deployments that can be rolled back to
/// - Showing deployment history in application dashboards
/// - Tracking successful deployment frequency for metrics
pub async fn get_successful_deployments(
    pool: &Pool<MySql>,
    app_id: i64,
    limit: i64,
) -> anyhow::Result<Vec<Deployment>> {
    let deployments = sqlx::query_as::<_, Deployment>(
        r#"SELECT * FROM deployments 
        WHERE app_id = ? AND status = 'deployed'
        ORDER BY created_at DESC 
        LIMIT ?"#,
    )
    .bind(app_id)
    .bind(limit)
    .fetch_all(pool)
    .await
    .context("Failed to fetch successful deployments")?;

    Ok(deployments)
}

/// Deletes a specific deployment from the database.
///
/// This function permanently removes a deployment record and should be used with caution.
/// It's typically used for cleanup operations or removing invalid deployments.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the deployment to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the deployment
/// * `Err(anyhow::Error)` - Failed to delete the deployment
///
/// # Warning
///
/// This operation is irreversible. Consider the implications before deleting deployments,
/// especially for applications in production environments.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_deployment(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM deployments WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete deployment")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves a paginated list of deployments for a specific application.
///
/// This function fetches deployments associated with a particular application,
/// with pagination support. Results are ordered by creation time in descending order
/// (newest first).
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose deployments to retrieve
/// * `limit` - Maximum number of deployments to return
/// * `offset` - Number of deployments to skip (for pagination)
///
/// # Returns
///
/// * `Ok(Vec<Deployment>)` - Successfully retrieved paginated list of deployments
/// * `Err(anyhow::Error)` - Failed to fetch deployments
///
/// # Pagination
///
/// The offset-based pagination works as follows:
/// - First page: offset=0, limit=N
/// - Second page: offset=N, limit=N
/// - Third page: offset=2*N, limit=N
///
/// # Use Cases
///
/// This function is preferred over `list_deployments` when dealing with applications
/// that have a large number of deployments, as it allows for efficient pagination.
pub async fn get_app_deployments(
    pool: &Pool<MySql>,
    app_id: i64,
    limit: i64,
    offset: i64,
) -> anyhow::Result<Vec<Deployment>> {
    let deployments = sqlx::query_as::<_, Deployment>(
        r#"SELECT * FROM deployments 
        WHERE app_id = ?
        ORDER BY created_at DESC
        LIMIT ? OFFSET ?"#,
    )
    .bind(app_id)
    .bind(limit)
    .bind(offset)
    .fetch_all(pool)
    .await
    .context("Failed to fetch app deployments")?;

    Ok(deployments)
}

/// Retrieves a deployment with its associated build information.
///
/// This function fetches a deployment record together with the build it's
/// associated with, combining the data in a single query. This is more efficient
/// than making separate queries for deployment and build information.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `deployment_id` - Unique identifier of the deployment to retrieve
///
/// # Returns
///
/// * `Ok((Deployment, Build))` - Successfully retrieved deployment and build information
/// * `Err(anyhow::Error)` - Failed to fetch data (including if not found)
///
/// # Use Cases
///
/// Common use cases include:
/// - Displaying detailed deployment information including the build being deployed
/// - Getting complete information for logs or auditing
/// - Providing comprehensive information for deployment status pages
///
/// # Note
///
/// This function performs a JOIN operation to fetch both deployment and build data
/// in a single query, which is more efficient than making two separate database calls.
pub async fn get_deployment_with_build(
    pool: &Pool<MySql>,
    deployment_id: i64,
) -> anyhow::Result<(Deployment, Build)> {
    let row = sqlx::query(
        r#"SELECT d.*, b.* FROM deployments d
        JOIN builds b ON d.build_id = b.id
        WHERE d.id = ?"#,
    )
    .bind(deployment_id)
    .fetch_one(pool)
    .await
    .context("Failed to fetch deployment with build")?;

    let deployment = Deployment::from_row(&row)?;
    let build = Build::from_row(&row)?;

    Ok((deployment, build))
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/instance.rs:

use super::super::tables::Instance;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Retrieves all instances for a specific application.
///
/// This function fetches all instances associated with an application, ordered by
/// creation time with the most recent first. It provides a complete view of all
/// compute resources allocated to an application.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose instances to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Instance>)` - Successfully retrieved list of instances
/// * `Err(anyhow::Error)` - Failed to fetch instances
///
/// # Use Cases
///
/// Common use cases include:
/// - Displaying all instances in an application dashboard
/// - Monitoring resource usage across an application
/// - Auditing instance allocation and lifecycle
pub async fn list_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<Vec<Instance>> {
    let instances = sqlx::query_as::<_, Instance>(
        "SELECT * FROM instances WHERE app_id = ? ORDER BY created_at DESC",
    )
    .bind(app_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch instances")?;

    Ok(instances)
}

/// Retrieves a specific instance by its unique identifier.
///
/// This function fetches detailed information about a single compute instance.
/// It's typically used when specific instance details are needed, such as
/// for status monitoring or management operations.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the instance to retrieve
///
/// # Returns
///
/// * `Ok(Instance)` - Successfully retrieved instance information
/// * `Err(anyhow::Error)` - Failed to fetch instance (including if not found)
///
/// # Error Handling
///
/// Returns an error if no instance with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_instance_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Instance> {
    let instance = sqlx::query_as::<_, Instance>("SELECT * FROM instances WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch instance")?;

    Ok(instance)
}

/// Creates a new compute instance for an application.
///
/// This function provisions a new compute instance for an application with the
/// specified instance type. The instance is initially created with a 'provisioning'
/// status and 'running' instance_status.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Identifier of the application this instance belongs to
/// * `instance_type` - Type of instance to create (e.g., 'small', 'medium', 'large')
///
/// # Returns
///
/// * `Ok(Instance)` - Successfully created instance record
/// * `Err(anyhow::Error)` - Failed to create instance record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # State Model
///
/// The instance is created with:
/// - `status`: 'provisioning' - Indicates the instance is being set up
/// - `instance_status`: 'running' - Indicates the intended operational state
///
/// These states will be updated as the instance progresses through its lifecycle.
pub async fn create_instance(
    pool: &Pool<MySql>,
    app_id: i64,
    instance_type: &str,
) -> anyhow::Result<Instance> {
    let mut tx = pool.begin().await?;

    let instance = sqlx::query_as::<_, Instance>(
        r#"INSERT INTO instances (
            app_id, instance_type, status, instance_status
        ) VALUES (?, ?, 'provisioning', 'running')"#,
    )
    .bind(app_id)
    .bind(instance_type)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create instance")?;

    tx.commit().await?;
    Ok(instance)
}

/// Updates the status and details of an existing instance.
///
/// This function modifies an instance record to reflect its current state and
/// associated runtime information. It's typically called during the instance
/// lifecycle as it changes state or is assigned to specific infrastructure.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the instance to update
/// * `status` - New provisioning status (e.g., 'provisioning', 'running', 'failed')
/// * `instance_status` - New operational status (e.g., 'running', 'stopped', 'terminated')
/// * `container_id` - Optional identifier of the container running the instance
/// * `node_name` - Optional name of the node hosting the instance
///
/// # Returns
///
/// * `Ok(Instance)` - Successfully updated instance record
/// * `Err(anyhow::Error)` - Failed to update instance
///
/// # Status Model
///
/// The instance has two status fields:
/// - `status`: Represents the provisioning lifecycle (provisioning, running, failed)
/// - `instance_status`: Represents the operational state (running, stopped, terminated)
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn update_instance_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
    instance_status: &str,
    container_id: Option<&str>,
    node_name: Option<&str>,
) -> anyhow::Result<Instance> {
    let mut tx = pool.begin().await?;

    let instance = sqlx::query_as::<_, Instance>(
        r#"UPDATE instances 
        SET status = ?, instance_status = ?, container_id = ?, node_name = ?, 
            updated_at = CURRENT_TIMESTAMP 
        WHERE id = ?"#,
    )
    .bind(status)
    .bind(instance_status)
    .bind(container_id)
    .bind(node_name)
    .bind(id)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to update instance status")?;

    tx.commit().await?;
    Ok(instance)
}

/// Deletes a specific instance from the database.
///
/// This function permanently removes an instance record from the database.
/// It's typically used for cleanup operations after an instance has been
/// terminated, or to remove invalid instances.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the instance to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the instance
/// * `Err(anyhow::Error)` - Failed to delete the instance
///
/// # Warning
///
/// This operation is irreversible and should generally only be performed after
/// ensuring that the actual compute resource has been properly terminated.
/// Otherwise, resource leaks may occur.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_instance(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM instances WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete instance")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves all running instances for a specific application.
///
/// This function fetches all instances in the 'running' state for an application,
/// ordered by creation time with the most recent first. It's useful for monitoring
/// active compute resources and managing application scaling.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose running instances to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Instance>)` - Successfully retrieved list of running instances
/// * `Err(anyhow::Error)` - Failed to fetch running instances
///
/// # Use Cases
///
/// Common use cases include:
/// - Monitoring active compute resources
/// - Load balancing traffic across running instances
/// - Determining if auto-scaling is necessary
/// - Checking application health through instance distribution
pub async fn get_running_instances(
    pool: &Pool<MySql>,
    app_id: i64,
) -> anyhow::Result<Vec<Instance>> {
    let instances = sqlx::query_as::<_, Instance>(
        r#"SELECT * FROM instances 
        WHERE app_id = ? AND instance_status = 'running'
        ORDER BY created_at DESC"#,
    )
    .bind(app_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch running instances")?;

    Ok(instances)
}

/// Counts the number of running instances for a specific application.
///
/// This function returns the total count of instances in the 'running' state
/// for an application. It's more efficient than fetching all instances and
/// counting them, especially when only the count is needed.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application
///
/// # Returns
///
/// * `Ok(i64)` - Successfully retrieved count of running instances
/// * `Err(anyhow::Error)` - Failed to count running instances
///
/// # Use Cases
///
/// Common use cases include:
/// - Auto-scaling decisions based on current instance count
/// - Monitoring application capacity
/// - Enforcing instance limits based on account tier
/// - Billing calculations based on active instance time
pub async fn count_running_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<i64> {
    let count = sqlx::query_scalar::<_, i64>(
        r#"SELECT COUNT(*) FROM instances 
        WHERE app_id = ? AND instance_status = 'running'"#,
    )
    .bind(app_id)
    .fetch_one(pool)
    .await
    .context("Failed to count running instances")?;

    Ok(count)
}

/// Terminates all running instances for a specific application.
///
/// This function marks all running instances of an application as 'terminated'.
/// It's typically used during application shutdown, maintenance, or redeployment
/// scenarios when all compute resources need to be released.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `app_id` - Unique identifier of the application whose instances to terminate
///
/// # Returns
///
/// * `Ok(())` - Successfully marked instances as terminated
/// * `Err(anyhow::Error)` - Failed to terminate instances
///
/// # Important
///
/// This function only updates the database records to reflect termination.
/// The actual termination of compute resources should be handled by a separate
/// process that reacts to these status changes.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Use Cases
///
/// Common scenarios for using this function include:
/// - Application shutdown or decommissioning
/// - Emergency resource release during cost overruns
/// - Preparing for maintenance or major version upgrades
/// - Responding to security incidents requiring isolation
pub async fn terminate_all_instances(pool: &Pool<MySql>, app_id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query(
        r#"UPDATE instances 
        SET status = 'terminated', 
            instance_status = 'terminated',
            updated_at = CURRENT_TIMESTAMP 
        WHERE app_id = ? AND instance_status = 'running'"#,
    )
    .bind(app_id)
    .execute(&mut *tx)
    .await
    .context("Failed to terminate instances")?;

    tx.commit().await?;
    Ok(())
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/metadata.rs:

use anyhow::{Context, Result};
use lazy_static::lazy_static;
use sqlx::{MySql, Pool};
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::Mutex;

/// Global mutex for synchronizing metadata operations.
///
/// This mutex prevents race conditions when multiple threads attempt to modify
/// the metadata table simultaneously. It's particularly important for operations
/// like table creation and key deduplication which require exclusive access.
lazy_static! {
    static ref METADATA_MUTEX: Mutex<()> = Mutex::new(());
}

/// Creates the metadata table in the database if it doesn't already exist.
///
/// This function ensures that the system has a place to store key-value metadata.
/// It uses a mutex to prevent multiple threads from attempting to create the table
/// simultaneously, and includes schema optimizations like indices and uniqueness constraints.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(())` - Table was successfully created or already existed
/// * `Err(anyhow::Error)` - Failed to create the table
///
/// # Concurrency
///
/// This function acquires the global metadata mutex to ensure thread safety.
/// If the table already exists, it returns immediately without performing any changes.
///
/// # Schema
///
/// The metadata table is created with the following schema:
/// - `id`: Auto-incrementing primary key
/// - `key`: Unique string identifier (indexed for fast lookups)
/// - `value`: Text field storing the metadata value
/// - `created_at`: Timestamp of when the record was created
/// - `updated_at`: Timestamp of the last update to the record
pub async fn create_meta_table(pool: &Pool<MySql>) -> Result<()> {
    // Acquire a lock to ensure only one thread can modify the metadata table at a time
    let _lock = METADATA_MUTEX.lock().await;

    // First check if table exists to prevent unnecessary queries
    if meta_table_exists_internal(pool).await? {
        return Ok(());
    }

    // Use stronger uniqueness enforcement in schema
    let result = sqlx::query(
        r#"
        CREATE TABLE IF NOT EXISTS metadata (
            id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
            `key` VARCHAR(255) NOT NULL,
            value TEXT NOT NULL,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
            updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
            UNIQUE KEY unique_key (`key`),
            INDEX idx_metadata_key (`key`)
        ) ENGINE=InnoDB
        "#,
    )
    .execute(pool)
    .await
    .context("Error creating metadata table")?;

    log::info!("Successfully created metadata table");

    // After creating the table, ensure no duplicates exist
    cleanup_duplicate_keys_internal(pool).await?;

    Ok(())
}

/// Retrieves a metadata value by its key.
///
/// This function performs a simple lookup in the metadata table to retrieve
/// the value associated with the provided key.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `key` - The unique key whose value to retrieve
///
/// # Returns
///
/// * `Ok(String)` - Successfully retrieved the value for the key
/// * `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist
///
/// # Error Handling
///
/// Returns an error if the key doesn't exist in the metadata table or if a database
/// error occurs during the query execution.
///
/// # Concurrency
///
/// This function doesn't acquire the metadata mutex since it only performs a read
/// operation, which doesn't risk data corruption.
pub async fn get_meta_value(pool: &Pool<MySql>, key: &str) -> Result<String> {
    // No need for mutex here since we're only reading
    let value = sqlx::query_scalar::<_, String>("SELECT value FROM metadata WHERE `key` = ?")
        .bind(key)
        .fetch_one(pool)
        .await
        .context(format!("Failed to fetch metadata value for key '{}'", key))?;

    Ok(value)
}

/// Sets a metadata value for a specific key.
///
/// This function stores a key-value pair in the metadata table. If the key already
/// exists, its value is updated. The operation is performed atomically within a
/// transaction and is protected by a mutex to prevent concurrent modifications.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `key` - The unique key to associate with the value
/// * `value` - The value to store
///
/// # Returns
///
/// * `Ok(())` - Successfully stored the key-value pair
/// * `Err(anyhow::Error)` - Failed to store the key-value pair
///
/// # Concurrency
///
/// This function acquires the global metadata mutex to ensure thread safety
/// when multiple threads attempt to modify the same key.
///
/// # Transaction Handling
///
/// This function uses a database transaction that:
/// 1. Deletes any existing entries with the same key
/// 2. Inserts the new key-value pair
///
/// If any part of this operation fails, the entire transaction is rolled back,
/// preserving data consistency.
pub async fn set_meta_value(pool: &Pool<MySql>, key: &str, value: &str) -> Result<()> {
    // Acquire a lock to ensure only one thread can modify a key at a time
    let _lock = METADATA_MUTEX.lock().await;

    // Use a transaction to ensure atomicity
    let mut tx = pool.begin().await.context("Failed to begin transaction")?;

    // First delete any existing entries with this key to ensure no duplicates
    sqlx::query("DELETE FROM metadata WHERE `key` = ?")
        .bind(key)
        .execute(&mut *tx)
        .await
        .context(format!(
            "Failed to delete existing metadata entry for key '{}'",
            key
        ))?;

    // Then insert the new value
    sqlx::query("INSERT INTO metadata (`key`, value) VALUES (?, ?)")
        .bind(key)
        .bind(value)
        .execute(&mut *tx)
        .await
        .context(format!("Failed to insert metadata value for key '{}'", key))?;

    // Commit the transaction
    tx.commit().await.context("Failed to commit transaction")?;

    Ok(())
}

/// Internal function to check if the metadata table exists.
///
/// This function checks if the metadata table exists in the current database
/// without acquiring the metadata mutex. It's intended for internal use by
/// functions that already hold the mutex.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(bool)` - True if the table exists, false otherwise
/// * `Err(anyhow::Error)` - Failed to check if the table exists
///
/// # Note
///
/// This is an internal function not protected by the metadata mutex.
/// It should only be called from functions that already hold the mutex
/// or where concurrent access is not a concern.
async fn meta_table_exists_internal(pool: &Pool<MySql>) -> Result<bool> {
    let table_exists = sqlx::query_scalar::<_, i64>(
        "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema = DATABASE() AND table_name = 'metadata'"
    )
    .fetch_one(pool)
    .await
    .context("Failed to check if metadata table exists")?;

    Ok(table_exists > 0)
}

/// Checks if the metadata table exists in the database.
///
/// This function provides a thread-safe way to check if the metadata table
/// has been created in the database.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(bool)` - True if the table exists, false otherwise
/// * `Err(anyhow::Error)` - Failed to check if the table exists
///
/// # Concurrency
///
/// This function doesn't acquire the metadata mutex since it only performs a read
/// operation, which doesn't risk data corruption.
pub async fn meta_table_exists(pool: &Pool<MySql>) -> Result<bool> {
    // No need for mutex here since we're only reading
    meta_table_exists_internal(pool).await
}

/// Internal function to clean up duplicate metadata keys.
///
/// This function identifies and resolves duplicate keys in the metadata table
/// by keeping only the most recently updated entry for each key. It's intended
/// for internal use by functions that already hold the metadata mutex.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(usize)` - Number of duplicate entries that were removed
/// * `Err(anyhow::Error)` - Failed to clean up duplicate keys
///
/// # Process
///
/// For each key with multiple entries, this function:
/// 1. Identifies the most recently updated entry by `updated_at` timestamp
/// 2. Deletes all other entries with the same key
/// 3. Logs a warning if duplicates were found
///
/// # Note
///
/// This is an internal function not protected by the metadata mutex.
/// It should only be called from functions that already hold the mutex.
async fn cleanup_duplicate_keys_internal(pool: &Pool<MySql>) -> Result<usize> {
    // Find duplicate keys
    let duplicates = sqlx::query_as::<_, (String,)>(
        r#"
        SELECT `key` FROM metadata 
        GROUP BY `key` 
        HAVING COUNT(*) > 1
        "#,
    )
    .fetch_all(pool)
    .await
    .context("Failed to fetch duplicate keys")?;

    let mut cleaned_count = 0;

    // For each duplicate key, keep only the latest entry
    for (key,) in duplicates {
        let mut tx = pool.begin().await?;

        // Get the ID of the most recently updated entry
        let latest_id = sqlx::query_scalar::<_, i64>(
            "SELECT id FROM metadata WHERE `key` = ? ORDER BY updated_at DESC LIMIT 1",
        )
        .bind(&key)
        .fetch_one(&mut *tx)
        .await
        .context(format!("Failed to get latest entry ID for key '{}'", key))?;

        // Delete all entries with this key except the latest one
        let deleted = sqlx::query("DELETE FROM metadata WHERE `key` = ? AND id != ?")
            .bind(&key)
            .bind(latest_id)
            .execute(&mut *tx)
            .await
            .context(format!(
                "Failed to delete duplicate entries for key '{}'",
                key
            ))?;

        cleaned_count += deleted.rows_affected() as usize;

        tx.commit().await.context("Failed to commit transaction")?;

        if cleaned_count > 0 {
            log::warn!(
                "Cleaned up {} duplicate entries for key '{}'",
                cleaned_count,
                key
            );
        }
    }

    Ok(cleaned_count)
}

/// Cleans up duplicate metadata keys in a thread-safe manner.
///
/// This function provides a public, mutex-protected interface to clean up
/// duplicate keys in the metadata table. It ensures that only one thread
/// can perform this operation at a time.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(usize)` - Number of duplicate entries that were removed
/// * `Err(anyhow::Error)` - Failed to clean up duplicate keys
///
/// # Concurrency
///
/// This function acquires the global metadata mutex to ensure thread safety
/// when cleaning up duplicate keys.
///
/// # Use Cases
///
/// This function is useful for:
/// - Periodic maintenance of the metadata table
/// - Resolving inconsistencies that might have been introduced by bugs
/// - Cleaning up after schema migrations or application upgrades
pub async fn cleanup_duplicate_keys(pool: &Pool<MySql>) -> Result<usize> {
    let _lock = METADATA_MUTEX.lock().await;
    cleanup_duplicate_keys_internal(pool).await
}

/// Initializes the metadata system, ensuring the table exists and is clean.
///
/// This function provides a safe way to initialize the metadata system by:
/// 1. Creating the metadata table if it doesn't exist
/// 2. Cleaning up any duplicate keys that might exist
///
/// It's designed to be called during application startup to ensure the metadata
/// system is in a consistent state before it's used.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(())` - Successfully initialized the metadata system
/// * `Err(anyhow::Error)` - Failed to initialize the metadata system
///
/// # Concurrency
///
/// This function acquires the global metadata mutex to ensure thread safety
/// during initialization.
///
/// # Warning
///
/// If duplicate keys are found and cleaned up during initialization, an error
/// is logged as this could indicate issues with the application's use of the
/// metadata API.
pub async fn initialize_metadata_system(pool: &Pool<MySql>) -> Result<()> {
    let _lock = METADATA_MUTEX.lock().await;

    // Create table if it doesn't exist
    if !meta_table_exists_internal(pool).await? {
        // Use direct query execution to create table
        sqlx::query(
            r#"
            CREATE TABLE IF NOT EXISTS metadata (
                id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
                `key` VARCHAR(255) NOT NULL,
                value TEXT NOT NULL,
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
                UNIQUE KEY unique_key (`key`),
                INDEX idx_metadata_key (`key`)
            ) ENGINE=InnoDB
            "#,
        )
        .execute(pool)
        .await
        .context("Error creating metadata table")?;

        log::info!("Successfully created metadata table");
    }

    // Always clean up any duplicates that may exist
    let cleaned = cleanup_duplicate_keys_internal(pool).await?;
    if cleaned > 0 {
        log::error!("Cleaned up {} total duplicate metadata entries during initialization, this could indicate issues with your usage of the matadata API", cleaned);
    }

    Ok(())
}

/// Cache implementation for metadata to reduce database access.
///
/// This cache maintains an in-memory copy of metadata values to minimize
/// database queries. It provides methods to get and set values, as well as
/// to refresh the entire cache from the database.
///
/// # Fields
///
/// * `pool` - Database connection pool for executing queries
/// * `cache` - In-memory hash map storing key-value pairs
///
/// # Thread Safety
///
/// This struct is not thread-safe on its own and should either be used from a
/// single thread or wrapped in a synchronization primitive like `Arc<Mutex<MetadataCache>>`.
///
/// # Performance Considerations
///
/// The cache can significantly reduce database load for frequently accessed
/// metadata values, but it can become stale if other processes modify the
/// metadata table directly. Use `refresh_cache` periodically or after expected
/// external changes.
pub struct MetadataCache {
    /// Database connection pool for executing queries
    pool: Pool<MySql>,
    /// In-memory cache of metadata key-value pairs
    cache: HashMap<String, String>,
}

impl MetadataCache {
    /// Creates a new metadata cache with an empty cache and the provided database pool.
    ///
    /// # Arguments
    ///
    /// * `pool` - Database connection pool for executing queries
    ///
    /// # Returns
    ///
    /// A new `MetadataCache` instance with an empty cache
    pub fn new(pool: Pool<MySql>) -> Self {
        Self {
            pool,
            cache: HashMap::new(),
        }
    }

    /// Retrieves a metadata value by its key, using the cache when possible.
    ///
    /// This method first checks the in-memory cache for the requested key.
    /// If the key is not found in the cache, it queries the database and
    /// updates the cache with the result.
    ///
    /// # Arguments
    ///
    /// * `key` - The unique key whose value to retrieve
    ///
    /// # Returns
    ///
    /// * `Ok(String)` - Successfully retrieved the value for the key
    /// * `Err(anyhow::Error)` - Failed to fetch the value or key doesn't exist
    ///
    /// # Cache Behavior
    ///
    /// This method:
    /// - Returns cached values without querying the database when possible
    /// - Automatically populates the cache with values fetched from the database
    /// - Does not refresh existing cache entries (use `refresh_cache` for that)
    pub async fn get(&mut self, key: &str) -> Result<String> {
        // Check cache first
        if let Some(value) = self.cache.get(key) {
            return Ok(value.clone());
        }

        // If not in cache, get from database
        let value = get_meta_value(&self.pool, key).await?;

        // Store in cache
        self.cache.insert(key.to_string(), value.clone());

        Ok(value)
    }

    /// Sets a metadata value for a specific key and updates the cache.
    ///
    /// This method updates both the database and the in-memory cache with
    /// the new key-value pair. This ensures that subsequent `get` calls
    /// will return the updated value without requiring a database query.
    ///
    /// # Arguments
    ///
    /// * `key` - The unique key to associate with the value
    /// * `value` - The value to store
    ///
    /// # Returns
    ///
    /// * `Ok(())` - Successfully stored the key-value pair
    /// * `Err(anyhow::Error)` - Failed to store the key-value pair
    ///
    /// # Error Handling
    ///
    /// If the database update fails, the cache is not updated, ensuring
    /// consistency between the cache and the database.
    pub async fn set(&mut self, key: &str, value: &str) -> Result<()> {
        // Update database
        set_meta_value(&self.pool, key, value).await?;

        // Update cache
        self.cache.insert(key.to_string(), value.to_string());

        Ok(())
    }

    /// Refreshes the entire cache from the database.
    ///
    /// This method clears the in-memory cache and reloads all metadata entries
    /// from the database. It's useful when the cache might be stale due to
    /// external changes to the metadata table.
    ///
    /// # Returns
    ///
    /// * `Ok(())` - Successfully refreshed the cache
    /// * `Err(anyhow::Error)` - Failed to refresh the cache
    ///
    /// # Use Cases
    ///
    /// This method is particularly useful in scenarios such as:
    /// - After application startup to prime the cache
    /// - After scheduled maintenance that might have modified metadata
    /// - When cache staleness is detected or suspected
    /// - Periodically in long-running applications to ensure cache freshness
    pub async fn refresh_cache(&mut self) -> Result<()> {
        // Clear cache
        self.cache.clear();

        // Get all metadata entries
        let entries = sqlx::query_as::<_, (String, String)>("SELECT `key`, value FROM metadata")
            .fetch_all(&self.pool)
            .await
            .context("Failed to fetch metadata entries for cache refresh")?;

        // Populate cache
        for (key, value) in entries {
            self.cache.insert(key, value);
        }

        Ok(())
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/mod.rs:

pub mod app;
pub mod audit_log;
pub mod build;
pub mod deployment;
pub mod instance;
pub mod metadata;
pub mod org;
pub mod permission;
pub mod region;
pub mod user;
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/org.rs:

use super::super::tables::Org;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Retrieves all organizations in the system, ordered by creation time.
///
/// This function fetches all organization records from the database, with
/// the most recently created organizations first. It provides a complete view
/// of all organizations in the system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(Vec<Org>)` - Successfully retrieved list of organizations
/// * `Err(anyhow::Error)` - Failed to fetch organizations
///
/// # Use Cases
///
/// Common use cases include:
/// - Administrative dashboards showing all organizations
/// - System-wide reports and analytics
/// - Multi-tenant application management
pub async fn list_orgs(pool: &Pool<MySql>) -> anyhow::Result<Vec<Org>> {
    let orgs = sqlx::query_as::<_, Org>("SELECT * FROM orgs ORDER BY created_at DESC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch organizations")?;

    Ok(orgs)
}

/// Retrieves a specific organization by its unique identifier.
///
/// This function fetches detailed information about a single organization record.
/// It's typically used when specific organization details are needed, such as
/// for displaying organization profiles or handling organization-specific operations.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the organization to retrieve
///
/// # Returns
///
/// * `Ok(Org)` - Successfully retrieved organization information
/// * `Err(anyhow::Error)` - Failed to fetch organization (including if not found)
///
/// # Error Handling
///
/// Returns an error if no organization with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_org_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Org> {
    let org = sqlx::query_as::<_, Org>("SELECT * FROM orgs WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch organization")?;

    Ok(org)
}

/// Creates a new organization in the system.
///
/// This function inserts a new organization record with the provided name.
/// It uses a transaction to ensure data consistency during the creation process.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `name` - Name of the new organization
///
/// # Returns
///
/// * `Ok(Org)` - Successfully created organization record
/// * `Err(anyhow::Error)` - Failed to create organization record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// The created organization will have system-generated values for:
/// - `id` - Auto-incremented primary key
/// - `created_at` - Timestamp of creation
/// - `updated_at` - Initially same as creation timestamp
pub async fn create_org(pool: &Pool<MySql>, name: &str) -> anyhow::Result<Org> {
    let mut tx = pool.begin().await?;

    let org = sqlx::query_as::<_, Org>("INSERT INTO orgs (name) VALUES (?)")
        .bind(name)
        .fetch_one(&mut *tx)
        .await
        .context("Failed to create organization")?;

    tx.commit().await?;
    Ok(org)
}

/// Updates an existing organization's information.
///
/// This function modifies an organization record with the provided name.
/// It also updates the `updated_at` timestamp to reflect the modification time.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the organization to update
/// * `name` - New name for the organization
///
/// # Returns
///
/// * `Ok(Org)` - Successfully updated organization record
/// * `Err(anyhow::Error)` - Failed to update organization
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Error Handling
///
/// Returns an error if no organization with the given ID exists or if a database
/// error occurs during the update operation.
pub async fn update_org(pool: &Pool<MySql>, id: i64, name: &str) -> anyhow::Result<Org> {
    let mut tx = pool.begin().await?;

    let org = sqlx::query_as::<_, Org>(
        "UPDATE orgs SET name = ?, updated_at = CURRENT_TIMESTAMP WHERE id = ?",
    )
    .bind(name)
    .bind(id)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to update organization")?;

    tx.commit().await?;
    Ok(org)
}

/// Deletes an organization from the system.
///
/// This function permanently removes an organization record from the database.
/// It should be used with caution, as it typically has significant implications
/// for associated data and user access.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the organization to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the organization
/// * `Err(anyhow::Error)` - Failed to delete the organization
///
/// # Warning
///
/// This operation is irreversible. Consider the implications before deleting
/// organizations, especially those with active users or resources.
///
/// # Important
///
/// This function only deletes the organization record itself. It does not cascade
/// delete related records such as organization members, applications, or other
/// resources associated with the organization. Consider implementing cascading
/// delete logic or foreign key constraints if needed.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_org(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM orgs WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete organization")?;

    tx.commit().await?;
    Ok(())
}

/// Adds a user as a member of an organization with a specific role.
///
/// This function creates a relationship between a user and an organization,
/// assigning the user a role within that organization. This role typically
/// determines the user's permissions and access level within the organization.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `org_id` - Unique identifier of the organization
/// * `user_id` - Unique identifier of the user to add
/// * `role` - Role to assign to the user within the organization (e.g., "admin", "member")
///
/// # Returns
///
/// * `Ok(())` - Successfully added the user to the organization
/// * `Err(anyhow::Error)` - Failed to add the user to the organization
///
/// # Uniqueness
///
/// This function assumes that the combination of `org_id` and `user_id`
/// must be unique in the orgmember table. If a user is already a member
/// of the organization, the operation will fail with a unique constraint violation.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn add_org_member(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
    role: &str,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("INSERT INTO orgmember (org_id, user_id, role) VALUES (?, ?, ?)")
        .bind(org_id)
        .bind(user_id)
        .bind(role)
        .execute(&mut *tx)
        .await
        .context("Failed to add organization member")?;

    tx.commit().await?;
    Ok(())
}

/// Removes a user from an organization.
///
/// This function deletes the relationship between a user and an organization,
/// effectively revoking the user's membership and access to the organization's resources.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `org_id` - Unique identifier of the organization
/// * `user_id` - Unique identifier of the user to remove
///
/// # Returns
///
/// * `Ok(())` - Successfully removed the user from the organization
/// * `Err(anyhow::Error)` - Failed to remove the user from the organization
///
/// # Important
///
/// This function only removes the membership relationship. It does not perform any
/// cleanup of resources owned by or associated with the user within the organization.
/// Additional logic may be needed to handle resource ownership transfer or deletion.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn remove_org_member(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM orgmember WHERE org_id = ? AND user_id = ?")
        .bind(org_id)
        .bind(user_id)
        .execute(&mut *tx)
        .await
        .context("Failed to remove organization member")?;

    tx.commit().await?;
    Ok(())
}

/// Updates a user's role within an organization.
///
/// This function modifies the role assigned to a user within an organization,
/// which typically affects their permissions and access level. This is useful
/// for promoting or demoting users within the organization's hierarchy.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `org_id` - Unique identifier of the organization
/// * `user_id` - Unique identifier of the user whose role to update
/// * `role` - New role to assign to the user (e.g., "admin", "member")
///
/// # Returns
///
/// * `Ok(())` - Successfully updated the user's role
/// * `Err(anyhow::Error)` - Failed to update the user's role
///
/// # Error Handling
///
/// Returns an error if the user is not a member of the organization or if a database
/// error occurs during the update operation.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Authorization Considerations
///
/// This function only performs the database operation to update a role. It does not
/// implement any authorization logic to determine if the requesting user has permission
/// to change roles. Such checks should be implemented in the business logic layer.
pub async fn update_org_member_role(
    pool: &Pool<MySql>,
    org_id: i64,
    user_id: i64,
    role: &str,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("UPDATE orgmember SET role = ? WHERE org_id = ? AND user_id = ?")
        .bind(role)
        .bind(org_id)
        .bind(user_id)
        .execute(&mut *tx)
        .await
        .context("Failed to update organization member role")?;

    tx.commit().await?;
    Ok(())
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/permission.rs:

use super::super::tables::{Permission, Role};
use anyhow::Context;
use sqlx::{MySql, Pool};

//=============================================================================
// Role Operations
//=============================================================================

/// Retrieves all roles in the system, ordered by creation time.
///
/// This function fetches all role records from the database, with
/// the most recently created roles first. It provides a complete view
/// of all roles defined in the system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(Vec<Role>)` - Successfully retrieved list of roles
/// * `Err(anyhow::Error)` - Failed to fetch roles
///
/// # Use Cases
///
/// Common use cases include:
/// - Administrative interfaces for role management
/// - Role selection dropdowns in user management interfaces
/// - System audit and compliance reporting
pub async fn list_roles(pool: &Pool<MySql>) -> anyhow::Result<Vec<Role>> {
    let roles = sqlx::query_as::<_, Role>("SELECT * FROM roles ORDER BY created_at DESC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch roles")?;

    Ok(roles)
}

/// Retrieves a specific role by its unique identifier.
///
/// This function fetches detailed information about a single role record.
/// It's typically used when specific role details are needed, such as
/// for displaying role information or editing role properties.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the role to retrieve
///
/// # Returns
///
/// * `Ok(Role)` - Successfully retrieved role information
/// * `Err(anyhow::Error)` - Failed to fetch role (including if not found)
///
/// # Error Handling
///
/// Returns an error if no role with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_role_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Role> {
    let role = sqlx::query_as::<_, Role>("SELECT * FROM roles WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch role")?;

    Ok(role)
}

/// Creates a new role in the system.
///
/// This function inserts a new role record with the provided name and description.
/// Roles are a fundamental component of the role-based access control (RBAC) system,
/// used to group related permissions and assign them to users.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `name` - Name of the new role (should be unique and descriptive)
/// * `description` - Optional description explaining the role's purpose
///
/// # Returns
///
/// * `Ok(Role)` - Successfully created role record
/// * `Err(anyhow::Error)` - Failed to create role record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// Creating a role doesn't automatically assign any permissions to it.
/// Use `assign_permission_to_role` to associate permissions with the newly created role.
pub async fn create_role(
    pool: &Pool<MySql>,
    name: &str,
    description: Option<&str>,
) -> anyhow::Result<Role> {
    let mut tx = pool.begin().await?;

    let role = sqlx::query_as::<_, Role>("INSERT INTO roles (name, description) VALUES (?, ?)")
        .bind(name)
        .bind(description)
        .fetch_one(&mut *tx)
        .await
        .context("Failed to create role")?;

    tx.commit().await?;
    Ok(role)
}

/// Updates an existing role's information.
///
/// This function modifies a role record with the provided name and/or description.
/// It supports partial updates, allowing you to update only the fields that need changing.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the role to update
/// * `name` - Optional new name for the role
/// * `description` - Optional new description for the role
///
/// # Returns
///
/// * `Ok(Role)` - Successfully updated role record
/// * `Err(anyhow::Error)` - Failed to update role
///
/// # Dynamic Query Building
///
/// This function dynamically builds an SQL query based on which parameters are provided.
/// Only the fields specified with Some values will be updated, while None values are ignored.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn update_role(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    description: Option<&str>,
) -> anyhow::Result<Role> {
    let mut tx = pool.begin().await?;

    // Start with base query
    let mut query = String::from("UPDATE roles SET id = id");

    // Add clauses for provided fields
    if let Some(name) = name {
        query.push_str(", name = ?");
    }
    if let Some(description) = description {
        query.push_str(", description = ?");
    }

    // Add WHERE clause
    query.push_str(" WHERE id = ?");

    // Prepare the query
    let mut db_query = sqlx::query_as::<_, Role>(&query);

    // Bind parameters for provided fields
    if let Some(name) = name {
        db_query = db_query.bind(name);
    }
    if let Some(description) = description {
        db_query = db_query.bind(description);
    }

    // Bind the ID parameter
    db_query = db_query.bind(id);

    // Execute the query
    let role = db_query
        .fetch_one(&mut *tx)
        .await
        .context("Failed to update role")?;

    tx.commit().await?;
    Ok(role)
}

/// Deletes a role from the system.
///
/// This function permanently removes a role record from the database.
/// It should be used with caution, as it affects user permissions and
/// may impact system access for users with this role.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the role to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the role
/// * `Err(anyhow::Error)` - Failed to delete the role
///
/// # Warning
///
/// This operation is irreversible. Before deleting a role, consider:
/// - Users with this role will lose the associated permissions
/// - Relationships in role_user and permissions_role tables may need to be cleaned up
/// - System functionality may be affected if critical roles are removed
///
/// # Important
///
/// Depending on the database schema, this operation may:
/// - Fail if foreign key constraints are enforced and the role is in use
/// - Leave orphaned records if cascading deletes are not configured
/// - Remove user access to system features
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_role(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM roles WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete role")?;

    tx.commit().await?;
    Ok(())
}

//=============================================================================
// Permission Operations
//=============================================================================

/// Retrieves all permissions in the system, ordered by ID.
///
/// This function fetches all permission records from the database, providing
/// a complete view of all defined permissions in the system. The results are
/// ordered by ID in ascending order, which typically reflects the order in
/// which permissions were created.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(Vec<Permission>)` - Successfully retrieved list of permissions
/// * `Err(anyhow::Error)` - Failed to fetch permissions
///
/// # Use Cases
///
/// Common use cases include:
/// - Administrative interfaces for permission management
/// - Permission assignment interfaces when configuring roles
/// - System audit and compliance reporting
pub async fn list_permissions(pool: &Pool<MySql>) -> anyhow::Result<Vec<Permission>> {
    let permissions = sqlx::query_as::<_, Permission>("SELECT * FROM permissions ORDER BY id ASC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch permissions")?;

    Ok(permissions)
}

/// Retrieves a specific permission by its unique identifier.
///
/// This function fetches detailed information about a single permission record.
/// It's typically used when specific permission details are needed, such as
/// for displaying permission information or checking permission properties.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the permission to retrieve
///
/// # Returns
///
/// * `Ok(Permission)` - Successfully retrieved permission information
/// * `Err(anyhow::Error)` - Failed to fetch permission (including if not found)
///
/// # Error Handling
///
/// Returns an error if no permission with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_permission_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Permission> {
    let permission = sqlx::query_as::<_, Permission>("SELECT * FROM permissions WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch permission")?;

    Ok(permission)
}

/// Creates a new permission in the system.
///
/// This function inserts a new permission record with the provided name,
/// description, and resource type. Permissions are a fundamental component
/// of the role-based access control (RBAC) system, representing specific
/// actions that can be performed on system resources.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `name` - Name of the new permission (should be unique and descriptive)
/// * `description` - Optional description explaining the permission's purpose
/// * `resource_type` - Type of resource this permission applies to (e.g., "app", "user", "deployment")
///
/// # Returns
///
/// * `Ok(Permission)` - Successfully created permission record
/// * `Err(anyhow::Error)` - Failed to create permission record
///
/// # Permission Naming
///
/// Permission names are typically formatted as verb-noun pairs describing an action
/// on a resource type, such as "create-app", "read-user", or "deploy-application".
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// Creating a permission doesn't automatically assign it to any roles.
/// Use `assign_permission_to_role` to associate the permission with roles.
pub async fn create_permission(
    pool: &Pool<MySql>,
    name: &str,
    description: Option<String>,
    resource_type: String,
) -> anyhow::Result<Permission> {
    let mut tx = pool.begin().await?;

    let permission = sqlx::query_as::<_, Permission>(
        "INSERT INTO permissions (name, description, resource_type) VALUES (?, ?, ?)",
    )
    .bind(name)
    .bind(description)
    .bind(resource_type)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create permission")?;

    tx.commit().await?;
    Ok(permission)
}

/// Updates an existing permission's information.
///
/// This function modifies a permission record with the provided name,
/// description, and/or resource type. It supports partial updates,
/// allowing you to update only the fields that need changing.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the permission to update
/// * `name` - Optional new name for the permission
/// * `description` - Optional new description for the permission
/// * `resource_type` - Optional new resource type for the permission
///
/// # Returns
///
/// * `Ok(Permission)` - Successfully updated permission record
/// * `Err(anyhow::Error)` - Failed to update permission
///
/// # Dynamic Query Building
///
/// This function dynamically builds an SQL query based on which parameters
/// are provided. Only the fields specified with Some values will be updated,
/// while None values are ignored.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Important
///
/// Changing a permission's properties may affect the behavior of the RBAC system.
/// Consider the impact on existing roles and users before making changes,
/// especially to the name or resource_type fields.
pub async fn update_permission(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    description: Option<&str>,
    resource_type: Option<&str>,
) -> anyhow::Result<Permission> {
    // Define which fields are being updated
    let update_fields = [
        (name.is_some(), "name = ?"),
        (description.is_some(), "description = ?"),
        (resource_type.is_some(), "resource_type = ?"),
    ];

    // Build update query with only the fields that have values
    let field_clauses = update_fields
        .iter()
        .filter(|(has_value, _)| *has_value)
        .enumerate()
        .map(|(i, (_, field))| {
            if i == 0 {
                format!(" SET {}", field)
            } else {
                format!(", {}", field)
            }
        })
        .collect::<String>();

    let query = format!("UPDATE permissions{} WHERE id = ?", field_clauses);

    // Start binding parameters
    let mut db_query = sqlx::query_as::<_, Permission>(&query);

    // Bind parameters
    if let Some(val) = name {
        db_query = db_query.bind(val);
    }
    if let Some(val) = description {
        db_query = db_query.bind(val);
    }
    if let Some(val) = resource_type {
        db_query = db_query.bind(val);
    }

    // Bind the ID parameter
    db_query = db_query.bind(id);

    // Execute the query in a transaction
    let mut tx = pool.begin().await?;
    let permission = db_query
        .fetch_one(&mut *tx)
        .await
        .context("Failed to update permission")?;

    tx.commit().await?;
    Ok(permission)
}

/// Deletes a permission from the system.
///
/// This function permanently removes a permission record from the database.
/// It should be used with caution, as it affects role capabilities and
/// may impact system access control.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the permission to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the permission
/// * `Err(anyhow::Error)` - Failed to delete the permission
///
/// # Warning
///
/// This operation is irreversible. Before deleting a permission, consider:
/// - Roles with this permission will lose the associated capability
/// - Relationships in permissions_role table may need to be cleaned up
/// - System functionality may be affected if critical permissions are removed
///
/// # Important
///
/// Depending on the database schema, this operation may:
/// - Fail if foreign key constraints are enforced and the permission is in use
/// - Leave orphaned records if cascading deletes are not configured
/// - Affect user access to system features
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_permission(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM permissions WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete permission")?;

    tx.commit().await?;
    Ok(())
}

//=============================================================================
// Role-Permission Operations
//=============================================================================

/// Assigns a permission to a role.
///
/// This function creates an association between a permission and a role,
/// granting the capability represented by the permission to users who have
/// the specified role. This is a core operation in the RBAC system for
/// building role capabilities.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `permission_id` - Unique identifier of the permission to assign
/// * `role_id` - Unique identifier of the role to receive the permission
///
/// # Returns
///
/// * `Ok(())` - Successfully assigned the permission to the role
/// * `Err(anyhow::Error)` - Failed to assign the permission
///
/// # Uniqueness
///
/// This function assumes that the combination of `permission_id` and `role_id`
/// must be unique in the permissions_role table. If this association already
/// exists, the operation will fail with a unique constraint violation.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// After this operation, all users who have the specified role will effectively
/// gain the assigned permission.
pub async fn assign_permission_to_role(
    pool: &Pool<MySql>,
    permission_id: i64,
    role_id: i64,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("INSERT INTO permissions_role (permissions_id, role_id) VALUES (?, ?)")
        .bind(permission_id)
        .bind(role_id)
        .execute(&mut *tx)
        .await
        .context("Failed to assign permission to role")?;

    tx.commit().await?;
    Ok(())
}

/// Removes a permission from a role.
///
/// This function deletes the association between a permission and a role,
/// revoking the capability represented by the permission from users who have
/// the specified role. This is used to adjust role capabilities in the RBAC system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `permission_id` - Unique identifier of the permission to remove
/// * `role_id` - Unique identifier of the role from which to remove the permission
///
/// # Returns
///
/// * `Ok(())` - Successfully removed the permission from the role
/// * `Err(anyhow::Error)` - Failed to remove the permission
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// After this operation, users who have the specified role will no longer have the
/// capability granted by this permission, unless they have another role that includes it.
pub async fn remove_permission_from_role(
    pool: &Pool<MySql>,
    permission_id: i64,
    role_id: i64,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM permissions_role WHERE permissions_id = ? AND role_id = ?")
        .bind(permission_id)
        .bind(role_id)
        .execute(&mut *tx)
        .await
        .context("Failed to remove permission from role")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves all permissions associated with a specific role.
///
/// This function fetches all permissions that have been assigned to a given role.
/// It's useful for displaying role capabilities or checking the full set of
/// permissions granted by a particular role.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `role_id` - Unique identifier of the role whose permissions to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Permission>)` - Successfully retrieved list of permissions for the role
/// * `Err(anyhow::Error)` - Failed to fetch role permissions
///
/// # Query Details
///
/// This function performs a JOIN operation between the permissions and permissions_role
/// tables to find all permissions associated with the specified role.
pub async fn get_role_permissions(
    pool: &Pool<MySql>,
    role_id: i64,
) -> anyhow::Result<Vec<Permission>> {
    let permissions = sqlx::query_as::<_, Permission>(
        r#"SELECT p.* FROM permissions p
        JOIN permissions_role pr ON p.id = pr.permissions_id
        WHERE pr.role_id = ?
        ORDER BY p.created_at DESC"#,
    )
    .bind(role_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch role permissions")?;

    Ok(permissions)
}

//=============================================================================
// User-Role Operations
//=============================================================================

/// Assigns a role to a user.
///
/// This function creates an association between a user and a role,
/// granting the user all permissions associated with that role.
/// This is a core operation in the RBAC system for controlling user access.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Unique identifier of the user to receive the role
/// * `role_id` - Unique identifier of the role to assign
///
/// # Returns
///
/// * `Ok(())` - Successfully assigned the role to the user
/// * `Err(anyhow::Error)` - Failed to assign the role
///
/// # Uniqueness
///
/// This function assumes that the combination of `user_id` and `role_id`
/// must be unique in the role_user table. If this association already exists,
/// the operation will fail with a unique constraint violation.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// After this operation, the user will have all permissions associated with
/// the assigned role, as determined by the permissions_role table.
pub async fn assign_role_to_user(
    pool: &Pool<MySql>,
    user_id: i64,
    role_id: i64,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("INSERT INTO role_user (user_id, role_id) VALUES (?, ?)")
        .bind(user_id)
        .bind(role_id)
        .execute(&mut *tx)
        .await
        .context("Failed to assign role to user")?;

    tx.commit().await?;
    Ok(())
}

/// Removes a role from a user.
///
/// This function deletes the association between a user and a role,
/// revoking all permissions granted by that role from the user.
/// This is used to adjust user access in the RBAC system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Unique identifier of the user from whom to remove the role
/// * `role_id` - Unique identifier of the role to remove
///
/// # Returns
///
/// * `Ok(())` - Successfully removed the role from the user
/// * `Err(anyhow::Error)` - Failed to remove the role
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// After this operation, the user will no longer have the permissions granted
/// by this role, unless they have other roles that include the same permissions.
pub async fn remove_role_from_user(
    pool: &Pool<MySql>,
    user_id: i64,
    role_id: i64,
) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM role_user WHERE user_id = ? AND role_id = ?")
        .bind(user_id)
        .bind(role_id)
        .execute(&mut *tx)
        .await
        .context("Failed to remove role from user")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves all roles assigned to a specific user.
///
/// This function fetches all roles that have been assigned to a given user.
/// It's useful for displaying user roles or checking role-based access control.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Unique identifier of the user whose roles to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Role>)` - Successfully retrieved list of roles for the user
/// * `Err(anyhow::Error)` - Failed to fetch user roles
///
/// # Query Details
///
/// This function performs a JOIN operation between the roles and role_user
/// tables to find all roles associated with the specified user.
pub async fn get_user_roles(pool: &Pool<MySql>, user_id: i64) -> anyhow::Result<Vec<Role>> {
    let roles = sqlx::query_as::<_, Role>(
        r#"SELECT r.* FROM roles r
        JOIN role_user ru ON r.id = ru.role_id
        WHERE ru.user_id = ?
        ORDER BY r.created_at DESC"#,
    )
    .bind(user_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch user roles")?;

    Ok(roles)
}

/// Retrieves all permissions effectively granted to a specific user.
///
/// This function computes the complete set of permissions a user has based on
/// all their assigned roles. It eliminates duplicate permissions when a user
/// has multiple roles that grant the same permission.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `user_id` - Unique identifier of the user whose permissions to retrieve
///
/// # Returns
///
/// * `Ok(Vec<Permission>)` - Successfully retrieved list of user permissions
/// * `Err(anyhow::Error)` - Failed to fetch user permissions
///
/// # Query Details
///
/// This function performs multiple JOIN operations across the permissions,
/// permissions_role, and role_user tables to calculate the effective permissions
/// for a user based on all their assigned roles.
///
/// # Performance Considerations
///
/// This query can be relatively expensive in systems with many roles and permissions.
/// Consider caching the results when appropriate, especially for frequently accessed users.
pub async fn get_user_permissions(
    pool: &Pool<MySql>,
    user_id: i64,
) -> anyhow::Result<Vec<Permission>> {
    let permissions = sqlx::query_as::<_, Permission>(
        r#"SELECT DISTINCT p.* FROM permissions p
        JOIN permissions_role pr ON p.id = pr.permissions_id
        JOIN role_user ru ON pr.role_id = ru.role_id
        WHERE ru.user_id = ?
        ORDER BY p.created_at DESC"#,
    )
    .bind(user_id)
    .fetch_all(pool)
    .await
    .context("Failed to fetch user permissions")?;

    Ok(permissions)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/region.rs:

use super::super::tables::Region;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Retrieves a paginated list of deployment regions.
///
/// This function fetches regions from the database with optional pagination support.
/// Results are ordered by creation time with the most recently created regions first.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `limit` - Optional maximum number of regions to return (defaults to 100 if not specified)
/// * `offset` - Optional number of regions to skip (for pagination)
///
/// # Returns
///
/// * `Ok(Vec<Region>)` - Successfully retrieved list of regions
/// * `Err(anyhow::Error)` - Failed to fetch regions
///
/// # Dynamic Query Building
///
/// This function uses SQLx's QueryBuilder to dynamically construct a SQL query
/// based on whether pagination parameters are provided. This approach is more
/// efficient than building strings manually and protects against SQL injection.
///
/// # Pagination
///
/// When both `limit` and `offset` are provided, standard SQL pagination is applied.
/// If only `limit` is provided, just the first N records are returned.
/// If neither is provided, all regions are returned (with a safety limit of 100).
pub async fn list_regions(
    pool: &Pool<MySql>,
    limit: Option<i64>,
    offset: Option<i64>,
) -> anyhow::Result<Vec<Region>> {
    let mut query_builder =
        sqlx::QueryBuilder::new("SELECT * FROM regions ORDER BY created_at DESC");

    if limit.is_some() || offset.is_some() {
        query_builder.push(" LIMIT ");
        query_builder.push_bind(limit.unwrap_or(100));

        if offset.is_some() {
            query_builder.push(" OFFSET ");
            query_builder.push_bind(offset.unwrap());
        }
    }

    let query = query_builder.build_query_as::<Region>();

    let regions = query
        .fetch_all(pool)
        .await
        .context("Failed to fetch regions")?;

    Ok(regions)
}

/// Retrieves a specific region by its unique identifier.
///
/// This function fetches detailed information about a single region record.
/// It's typically used when specific region details are needed, such as
/// for displaying region information or resource allocation.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the region to retrieve
///
/// # Returns
///
/// * `Ok(Region)` - Successfully retrieved region information
/// * `Err(anyhow::Error)` - Failed to fetch region (including if not found)
///
/// # Error Handling
///
/// Returns an error if no region with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_region_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<Region> {
    let region = sqlx::query_as::<_, Region>("SELECT * FROM regions WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch region")?;

    Ok(region)
}

/// Creates a new deployment region in the system.
///
/// This function registers a new region for application deployments.
/// Regions typically represent geographical deployment locations or
/// distinct cloud provider environments.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `name` - Name of the region (typically a geographical identifier like "us-east", "eu-west")
/// * `provider` - Cloud or infrastructure provider (e.g., "aws", "gcp", "azure", "on-prem")
/// * `status` - Initial status of the region (e.g., "provisioning", "active", "maintenance")
///
/// # Returns
///
/// * `Ok(Region)` - Successfully created region record
/// * `Err(anyhow::Error)` - Failed to create region record
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Common Region States
///
/// Typical region status values include:
/// - "provisioning" - Region is being set up and not yet ready for deployments
/// - "active" - Region is fully operational and can accept deployments
/// - "maintenance" - Region is temporarily unavailable for new deployments
/// - "deprecated" - Region is being phased out, no new deployments accepted
/// - "unavailable" - Region is not currently operational
pub async fn create_region(
    pool: &Pool<MySql>,
    name: &str,
    provider: &str,
    status: &str,
) -> anyhow::Result<Region> {
    let mut tx = pool.begin().await?;

    let region = sqlx::query_as::<_, Region>(
        "INSERT INTO regions (name, provider, status) VALUES (?, ?, ?)",
    )
    .bind(name)
    .bind(provider)
    .bind(status)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create region")?;

    tx.commit().await?;
    Ok(region)
}

/// Updates the status of an existing deployment region.
///
/// This function changes the operational status of a region, which affects
/// whether new deployments can be directed to it. Status changes are critical
/// operations that can affect application availability and deployment strategies.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the region to update
/// * `status` - New status for the region (e.g., "active", "maintenance", "unavailable")
///
/// # Returns
///
/// * `Ok(Region)` - Successfully updated region record
/// * `Err(anyhow::Error)` - Failed to update region
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Operational Impact
///
/// Changing a region's status may have significant operational impacts:
/// - Setting to "maintenance" or "unavailable" prevents new deployments
/// - Status changes should be coordinated with deployment schedules
/// - Monitoring systems may need to be updated based on region status
/// - Load balancers may need reconfiguration after status changes
pub async fn update_region_status(
    pool: &Pool<MySql>,
    id: i64,
    status: &str,
) -> anyhow::Result<Region> {
    let mut tx = pool.begin().await?;

    let region = sqlx::query_as::<_, Region>("UPDATE regions SET status = ? WHERE id = ?")
        .bind(status)
        .bind(id)
        .fetch_one(&mut *tx)
        .await
        .context("Failed to update region status")?;

    tx.commit().await?;
    Ok(region)
}

/// Deletes a deployment region from the system.
///
/// This function permanently removes a region record from the database.
/// It should be used with extreme caution, as it may affect deployed applications
/// and infrastructure allocation.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the region to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the region
/// * `Err(anyhow::Error)` - Failed to delete the region
///
/// # Warning
///
/// This operation is irreversible and potentially dangerous. Instead of deleting
/// regions, consider changing their status to "deprecated" or "unavailable" first,
/// and ensure no active deployments exist in the region before deletion.
///
/// # Cascading Effects
///
/// Depending on the database schema and application logic:
/// - Deployed applications in this region may lose their region reference
/// - Foreign key constraints may prevent deletion if the region is in use
/// - Monitoring, billing, and operational systems may be affected
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_region(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM regions WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete region")?;

    tx.commit().await?;
    Ok(())
}

/// Retrieves all active deployment regions.
///
/// This function fetches all regions with a status of "active", indicating
/// they are available for new deployments. It's typically used for deployment
/// target selection and region availability displays.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(Vec<Region>)` - Successfully retrieved list of active regions
/// * `Err(anyhow::Error)` - Failed to fetch active regions
///
/// # Use Cases
///
/// Common use cases include:
/// - Populating region selection dropdowns in deployment interfaces
/// - Determining valid deployment targets for automated processes
/// - Calculating resource availability across active regions
/// - Health status dashboards showing operational deployment locations
///
/// # Query Details
///
/// Results are filtered by status="active" and ordered by creation time,
/// with the most recently created regions appearing first in the list.
pub async fn get_active_regions(pool: &Pool<MySql>) -> anyhow::Result<Vec<Region>> {
    let regions = sqlx::query_as::<_, Region>(
        "SELECT * FROM regions WHERE status = 'active' ORDER BY created_at DESC",
    )
    .fetch_all(pool)
    .await
    .context("Failed to fetch active regions")?;

    Ok(regions)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/queries/user.rs:

use super::super::tables::User;
use anyhow::Context;
use sqlx::{MySql, Pool};

/// Retrieves all users in the system, ordered by creation time.
///
/// This function fetches all user records from the database, with
/// the most recently created users first. It provides a complete view
/// of all users registered in the system.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
///
/// # Returns
///
/// * `Ok(Vec<User>)` - Successfully retrieved list of users
/// * `Err(anyhow::Error)` - Failed to fetch users
///
/// # Use Cases
///
/// Common use cases include:
/// - Administrative dashboards showing all system users
/// - User management interfaces
/// - User activity reports and analytics
pub async fn list_users(pool: &Pool<MySql>) -> anyhow::Result<Vec<User>> {
    let users = sqlx::query_as::<_, User>("SELECT * FROM users ORDER BY created_at DESC")
        .fetch_all(pool)
        .await
        .context("Failed to fetch users")?;

    Ok(users)
}

/// Retrieves a specific user by their unique identifier.
///
/// This function fetches detailed information about a single user record.
/// It's typically used when specific user details are needed, such as
/// for displaying user profiles or performing user-specific operations.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the user to retrieve
///
/// # Returns
///
/// * `Ok(User)` - Successfully retrieved user information
/// * `Err(anyhow::Error)` - Failed to fetch user (including if not found)
///
/// # Error Handling
///
/// Returns an error if no user with the given ID exists or if a database
/// error occurs during the query execution.
pub async fn get_user_by_id(pool: &Pool<MySql>, id: i64) -> anyhow::Result<User> {
    let user = sqlx::query_as::<_, User>("SELECT * FROM users WHERE id = ?")
        .bind(id)
        .fetch_one(pool)
        .await
        .context("Failed to fetch user")?;

    Ok(user)
}

/// Retrieves a user by their email address.
///
/// This function fetches a user record based on their email address, which
/// serves as a unique identifier in many authentication and user management
/// scenarios. It's commonly used during login processes and for email verification.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `email` - Email address of the user to retrieve
///
/// # Returns
///
/// * `Ok(User)` - Successfully retrieved user information
/// * `Err(anyhow::Error)` - Failed to fetch user (including if not found)
///
/// # Error Handling
///
/// Returns an error if no user with the given email exists or if a database
/// error occurs during the query execution.
///
/// # Note
///
/// This function assumes email addresses are unique in the system. If your
/// database schema does not enforce this constraint, it's possible to retrieve
/// multiple users with the same email, in which case this function would return
/// the first match.
pub async fn get_user_by_email(pool: &Pool<MySql>, email: &str) -> anyhow::Result<User> {
    let user = sqlx::query_as::<_, User>("SELECT * FROM users WHERE email = ?")
        .bind(email)
        .fetch_one(pool)
        .await
        .context("Failed to fetch user by email")?;

    Ok(user)
}

/// Creates a new user in the system.
///
/// This function inserts a new user record with the provided information.
/// New users are created with the 'active' flag set to true by default.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `email` - User's email address (must be unique)
/// * `name` - User's display name
/// * `password` - User's password (should be pre-hashed for security)
/// * `salt` - Cryptographic salt used in the password hashing process
///
/// # Returns
///
/// * `Ok(User)` - Successfully created user record
/// * `Err(anyhow::Error)` - Failed to create user record
///
/// # Security Considerations
///
/// This function expects the password to be pre-hashed before being passed in.
/// It does not perform any password hashing itself, as this is typically handled
/// by a higher-level security service. Never pass plain text passwords to this function.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn create_user(
    pool: &Pool<MySql>,
    email: &str,
    name: &str,
    password: &str, // Should be pre-hashed
    salt: &str,
) -> anyhow::Result<User> {
    let mut tx = pool.begin().await?;

    let user = sqlx::query_as::<_, User>(
        r#"INSERT INTO users (
            email, name, password, salt, active
        ) VALUES (?, ?, ?, ?, true)"#,
    )
    .bind(email)
    .bind(name)
    .bind(password)
    .bind(salt)
    .fetch_one(&mut *tx)
    .await
    .context("Failed to create user")?;

    tx.commit().await?;
    Ok(user)
}

/// Updates an existing user's information.
///
/// This function modifies a user record with the provided information.
/// It supports partial updates, allowing you to update only the fields that need changing.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the user to update
/// * `name` - Optional new name for the user
/// * `email` - Optional new email address for the user
/// * `active` - Optional new active status for the user
///
/// # Returns
///
/// * `Ok(User)` - Successfully updated user record
/// * `Err(anyhow::Error)` - Failed to update user
///
/// # Dynamic Query Building
///
/// This function dynamically builds an SQL query based on which parameters are provided.
/// Only the fields specified with Some values will be updated, while None values are ignored.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
///
/// # Note
///
/// This function does not support updating passwords. Password updates should be
/// handled by a dedicated function with appropriate security measures.
pub async fn update_user(
    pool: &Pool<MySql>,
    id: i64,
    name: Option<&str>,
    email: Option<&str>,
    active: Option<bool>,
) -> anyhow::Result<User> {
    let mut tx = pool.begin().await?;

    let mut query = String::from("UPDATE users SET updated_at = CURRENT_TIMESTAMP");

    if let Some(name) = name {
        query.push_str(", name = ?");
    }
    if let Some(email) = email {
        query.push_str(", email = ?");
    }
    if let Some(active) = active {
        query.push_str(", active = ?");
    }

    query.push_str(" WHERE id = ?");

    let mut db_query = sqlx::query_as::<_, User>(&query);

    if let Some(name) = name {
        db_query = db_query.bind(name);
    }
    if let Some(email) = email {
        db_query = db_query.bind(email);
    }
    if let Some(active) = active {
        db_query = db_query.bind(active);
    }

    db_query = db_query.bind(id);

    let user = db_query
        .fetch_one(&mut *tx)
        .await
        .context("Failed to update user")?;

    tx.commit().await?;
    Ok(user)
}

/// Deletes a user from the system.
///
/// This function permanently removes a user record from the database.
/// It should be used with caution, as it typically has significant implications
/// for data integrity and user experience.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `id` - Unique identifier of the user to delete
///
/// # Returns
///
/// * `Ok(())` - Successfully deleted the user
/// * `Err(anyhow::Error)` - Failed to delete the user
///
/// # Warning
///
/// This operation is irreversible. Consider the implications before deleting
/// users, especially those with existing data or relationships in the system.
/// For many applications, it may be preferable to deactivate users by setting
/// their 'active' flag to false rather than deleting them completely.
///
/// # Important
///
/// This function only deletes the user record itself. It does not cascade
/// delete related records such as user roles, permissions, or content created
/// by the user. Consider implementing cascading delete logic or foreign key
/// constraints if needed.
///
/// # Transaction Handling
///
/// This function uses a database transaction to ensure atomicity of the operation.
/// If any part of the operation fails, the entire operation is rolled back.
pub async fn delete_user(pool: &Pool<MySql>, id: i64) -> anyhow::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query("DELETE FROM users WHERE id = ?")
        .bind(id)
        .execute(&mut *tx)
        .await
        .context("Failed to delete user")?;

    tx.commit().await?;
    Ok(())
}

/// Authenticates a user using email and password.
///
/// This function attempts to retrieve a user record with the provided email
/// and hashed password combination. It's used during login processes to verify
/// user credentials.
///
/// # Arguments
///
/// * `pool` - Database connection pool for executing the query
/// * `email` - Email address entered by the user
/// * `password` - Password entered by the user (should be pre-hashed)
///
/// # Returns
///
/// * `Ok(User)` - Successfully authenticated user
/// * `Err(anyhow::Error)` - Authentication failed or user doesn't exist
///
/// # Security Considerations
///
/// This function expects the password to be pre-hashed before being passed in.
/// It does not perform any password hashing itself, as this is typically handled
/// by a higher-level security service that:
///
/// 1. Retrieves the user and their salt using `get_user_by_email`
/// 2. Uses the salt to hash the provided password
/// 3. Calls this function with the properly hashed password
///
/// # Error Handling
///
/// For security reasons, this function provides a generic error message
/// regardless of whether the email wasn't found or the password was incorrect.
/// This prevents information leakage about existing email addresses.
pub async fn login_user(
    pool: &Pool<MySql>,
    email: &str,
    password: &str, // Should be pre-hashed
) -> anyhow::Result<User> {
    let user = sqlx::query_as::<_, User>("SELECT * FROM users WHERE email = ? AND password = ?")
        .bind(email)
        .bind(password)
        .fetch_one(pool)
        .await
        .context("Failed to login user")?;

    Ok(user)
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/db/v1/tables.rs:

use chrono::{DateTime, Utc};
use serde::{Deserialize, Serialize};

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct User {
    pub id: i64,
    pub name: String,
    pub salt: String,
    pub email: String,
    pub active: bool,
    pub password: String,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
    pub last_login_at: Option<DateTime<Utc>>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct App {
    pub id: i64,
    pub name: String,
    pub org_id: i64,
    pub git_repo: Option<String>,
    pub region_id: Option<i64>,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
    pub git_branch: Option<String>,
    pub maintenance_mode: bool,
    pub container_image_url: Option<String>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Org {
    pub id: i64,
    pub name: String,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Region {
    pub id: i64,
    pub name: String,
    pub provider: String, // enum in DB: 'kubernetes' or 'custom'
    pub status: String,   // enum in DB: 'active', 'maintenance', 'offline'
    pub created_at: DateTime<Utc>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Role {
    pub id: i64,
    pub name: String,
    pub created_at: DateTime<Utc>,
    pub description: Option<String>,
}

#[derive(Debug, sqlx::FromRow, Serialize, Deserialize)]
pub struct Permission {
    pub id: i64,
    pub name: String,
    pub created_at: DateTime<Utc>,
    pub description: Option<String>,
    pub resource_type: Option<String>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Build {
    pub id: i64,
    pub app_id: i64,
    pub source_version: Option<String>,
    pub commit_sha: Option<String>,
    pub commit_message: Option<String>,
    pub author: Option<String>,
    pub status: String, // enum: 'pending', 'building', 'succeeded', 'failed', 'canceled'
    pub build_pack_used: Option<String>,
    pub build_pack_url: Option<String>,
    pub build_pack_version: Option<String>,
    pub build_image: Option<String>,
    pub build_arguments: Option<serde_json::Value>,
    pub build_environment: Option<serde_json::Value>,
    pub build_cache_key: Option<String>,
    pub log_url: Option<String>,
    pub artifact_url: Option<String>,
    pub artifact_checksum: Option<String>,
    pub artifact_size: Option<i64>,
    pub error_message: Option<String>,
    pub started_at: Option<DateTime<Utc>>,
    pub completed_at: Option<DateTime<Utc>>,
    pub build_duration: Option<i32>, // in seconds
    pub created_at: DateTime<Utc>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Deployment {
    pub id: i64,
    pub status: String, // enum: 'pending', 'in_progress', 'deployed', 'failed'
    pub app_id: i64,
    pub build_id: i64,
    pub created_at: DateTime<Utc>,
    pub started_at: Option<DateTime<Utc>>,
    pub completed_at: Option<DateTime<Utc>>,
}

#[derive(Debug, sqlx::FromRow, Serialize)]
pub struct Instance {
    pub id: i64,
    pub app_id: i64,
    pub instance_type: String,
    pub guid: String,
    pub status: String, // enum: 'running', 'starting', 'stopping', 'stopped', 'crashed', 'terminated', 'unknown'
    pub container_id: Option<String>,
    pub container_ip: Option<String>,
    pub allocation_id: Option<i64>,
    pub node_id: Option<i64>,
    pub instance_index: i32,
    pub last_health_check: Option<DateTime<Utc>>,
    pub health_status: String, // enum: 'healthy', 'unhealthy', 'unknown'
    pub cpu_usage: Option<f64>,
    pub memory_usage: Option<f64>,
    pub disk_usage: Option<f64>,
    pub uptime: Option<i32>,
    pub restart_count: Option<i32>,
    pub last_restart_reason: Option<String>,
    pub start_time: Option<DateTime<Utc>>,
    pub stop_time: Option<DateTime<Utc>>,
    pub exit_code: Option<i32>,
    pub exit_reason: Option<String>,
    pub scheduler_metadata: Option<serde_json::Value>,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}

#[derive(Debug, sqlx::FromRow, Serialize, Deserialize)]
pub struct AuditLog {
    pub id: i64,
    pub org_id: Option<i64>,
    pub action: String,
    pub user_id: Option<i64>,
    pub created_at: DateTime<Utc>,
    pub resource_id: Option<String>,
    pub resource_type: String,
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/leader.rs:

use std::sync::Arc;
use std::time::Duration;
use tokio::sync::RwLock;
use tokio::time;

use crate::state::SharedState;
use crate::CLUSTER_MANAGER;

/// Manages leader election in the OmniOrchestrator cluster.
///
/// The LeaderElection module is responsible for determining which node in the cluster
/// should act as the leader. It implements a simple deterministic leader election
/// algorithm based on node IDs to ensure that exactly one node assumes the leader role.
///
/// Leader election is a critical component in distributed systems that ensures:
/// - Coordination responsibilities are clearly assigned
/// - A single point of truth exists for cluster-wide decisions
/// - System stability is maintained through consistent leadership
///
/// The election process runs periodically to accommodate cluster changes such as
/// nodes joining or leaving the system.
pub struct LeaderElection {
    /// Unique identifier for the current node
    node_id: Arc<str>,

    /// Shared state that tracks leadership status and cluster information
    state: Arc<RwLock<SharedState>>,

    /// Timestamp of the last heartbeat received
    /// This can be used for more sophisticated leader election algorithms
    /// that take into account node responsiveness
    #[allow(unused)]
    last_heartbeat: Arc<RwLock<std::time::Instant>>,
}

impl LeaderElection {
    /// Creates a new LeaderElection instance.
    ///
    /// Initializes the leader election module with the current node's identity
    /// and a reference to the shared state. The last_heartbeat is initialized to
    /// the current time.
    ///
    /// # Arguments
    ///
    /// * `node_id` - Unique identifier for the current node
    /// * `state` - Shared state for tracking leadership status
    ///
    /// # Returns
    ///
    /// A new LeaderElection instance ready to begin the election process
    pub fn new(node_id: Arc<str>, state: Arc<RwLock<SharedState>>) -> Self {
        Self {
            node_id,
            state,
            last_heartbeat: Arc::new(RwLock::new(std::time::Instant::now())),
        }
    }

    /// Starts the leader election process.
    ///
    /// This method begins a continuous cycle of leader elections at a fixed interval.
    /// Once started, it will periodically execute the election_cycle method to
    /// determine the current leader based on the existing cluster composition.
    ///
    /// The election happens every 5 seconds, which provides a balance between
    /// responsiveness to cluster changes and system overhead.
    ///
    /// # Note
    ///
    /// This method runs indefinitely in a loop and should typically be
    /// spawned in its own task or thread.
    pub async fn start(&self) {
        // Create a timer that ticks every 5 seconds
        let mut interval = time::interval(Duration::from_secs(5));

        // Run the election cycle on each tick
        loop {
            interval.tick().await;
            self.election_cycle().await;
        }
    }

    /// Performs a single leader election cycle.
    ///
    /// This method implements the core leader election algorithm, which follows
    /// these steps:
    /// 1. Retrieve all nodes in the cluster
    /// 2. Sort the nodes by ID for deterministic selection
    /// 3. Select the first node in the sorted list as the leader
    /// 4. Update the shared state with the election results
    ///
    /// The algorithm is intentionally simple and deterministic, ensuring that all
    /// nodes will independently arrive at the same conclusion about who the leader is,
    /// without requiring additional communication.
    ///
    /// # Special Cases
    ///
    /// - If the cluster contains only one node, that node becomes the leader.
    /// - If the cluster contains no nodes (which shouldn't happen as the current node
    ///   should always be included), the current node becomes the leader by default.
    ///
    /// # Side Effects
    ///
    /// - Updates the shared state to reflect the new leader
    /// - Logs information about the election process and results
    async fn election_cycle(&self) {
        // Get reference to cluster manager and retrieve all nodes
        let cluster_manager = CLUSTER_MANAGER.read().await;
        let nodes = cluster_manager.get_nodes_and_self().await;

        // Log participating nodes for debugging
        log::info!("Nodes participating in election:");
        for node in &nodes {
            log::info!("  - {}", node.id);
        }

        // Acquire write lock on shared state to update leadership information
        let mut state = self.state.write().await;

        // Sort nodes by ID for deterministic leader selection
        // This ensures all nodes will independently choose the same leader
        let mut sorted_nodes = nodes.clone();
        sorted_nodes.sort_by(|a, b| a.id.cmp(&b.id));
        log::info!("Sorted nodes: {:?}", sorted_nodes);

        // Handle the case where this is the only node (or no nodes, which shouldn't happen)
        if sorted_nodes.is_empty() {
            state.is_leader = true;
            state.leader_id = Some(self.node_id.clone());
            log::info!("Single node {} becoming leader", self.node_id);
            return;
        }

        // First node in sorted list becomes leader
        let leader = &sorted_nodes[0];
        let is_self_leader = leader.id == self.node_id;
        log::info!("Leader logic: {} == {}", leader.id, self.node_id);

        // Update state with leader information
        state.is_leader = is_self_leader;
        state.leader_id = Some(leader.id.clone());

        // Log election results
        log::info!("Leader elected: {})", leader.id);
        log::info!(
            "This node ({}) is {}",
            self.node_id,
            if is_self_leader { "leader" } else { "follower" }
        );
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/logger.rs:

use std::fs::OpenOptions;
use std::io::{self, Write};
use std::sync::Arc;

use colored::Colorize;
use lazy_static::lazy_static;
use log::{Level, Log, Metadata, Record};
// use once_cell::sync::Lazy;
use parking_lot::Mutex;

lazy_static! {
    pub static ref LOGGER: DynamicLogger = DynamicLogger::new();
}

// A logger that dynamically switches between file and stdout
pub struct DynamicLogger {
    pub writer: Arc<Mutex<Box<dyn Write + Send>>>,
}

impl Default for DynamicLogger {
    fn default() -> Self {
        Self::new()
    }
}

impl DynamicLogger {
    pub fn new() -> Self {
        Self {
            writer: Arc::new(Mutex::new(Box::new(io::stdout()))),
        }
    }

    pub fn write_to_file(&self, file_path: &str) {
        let file = OpenOptions::new()
            .create(true)
            .append(true)
            .open(file_path)
            .expect("Failed to open log file");

        *self.writer.lock() = Box::new(file);
    }

    pub fn write_to_stdout(&self) {
        *self.writer.lock() = Box::new(io::stdout());
    }

    fn colorize_level(level: Level) -> colored::ColoredString {
        match level {
            Level::Error => "ERROR".red(),
            Level::Warn => "WARN".yellow(),
            Level::Info => "INFO".green(),
            Level::Debug => "DEBUG".blue(),
            Level::Trace => "TRACE".cyan(),
        }
    }
}

impl Log for DynamicLogger {
    fn enabled(&self, metadata: &Metadata) -> bool {
        let target = metadata.target();
        let is_relevant_target = target.starts_with("wgpu")
            || target.starts_with("winit")
            || target.starts_with(env!("CARGO_PKG_NAME")); // Current crate name

        is_relevant_target && metadata.level() <= Level::Debug
    }

    fn log(&self, record: &Record) {
        if self.enabled(record.metadata()) {
            let mut writer = self.writer.lock();
            let level = Self::colorize_level(record.level()); // Apply coloring
            writeln!(
                writer,
                "{} [{}] - {}",
                chrono::Local::now().format("%Y-%m-%d %H:%M:%S"),
                level,
                record.args()
            )
            .unwrap();
        }
    }

    fn flush(&self) {
        let mut writer = self.writer.lock();
        writer.flush().unwrap();
    }
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/main.rs:

//-----------------------------------------------------------------------------
// OmniOrchestrator - A distributed system for managing and orchestrating
//-----------------------------------------------------------------------------
// Maintained by: Tristan J. Poland, Maxine Deandrade, Caznix, Haywood Spartian
// and the OmniCloud community.
//-----------------------------------------------------------------------------
// This is the entry point for the OmniOrchestrator server application.
// It is responsible of managing the entirity of the OmniCloud platform
// and its various components, including the database, API, and cluster
// management. It also handles bootstrapping when a new platform is created
// and provides a load balanced API for interacting with the platform's
// various components.
//-----------------------------------------------------------------------------

mod api;
mod cluster;
mod config;
mod db;
mod leader;
mod logger;
mod state;

// Import Third-party crates
use anyhow::anyhow;
use anyhow::Result;
use colored::Colorize;
use env_logger::{Builder, Target};
use lazy_static::lazy_static;
use reqwest::Client;
use rocket::Build;
use rocket::Rocket;
use serde::{Deserialize, Serialize};
use sqlx::mysql::MySqlPool;
use std::fs::File;
use std::io::Write;
use std::time::Duration;
use std::{env, sync::Arc};
use tokio::sync::RwLock;

// Import other pieces of modules for use
use crate::cluster::{ClusterManager, NodeInfo};
use crate::config::ServerConfig;
use crate::config::SERVER_CONFIG;
use crate::leader::LeaderElection;
use crate::state::SharedState;
use api::*; // We import this so we can mount the various routes for different API versions

#[macro_use]
extern crate rocket;

/// Extension trait for mounting multiple routes to a Rocket instance
trait RocketExt {
    /// Mount multiple route groups at once to simplify route registration
    ///
    /// # Arguments
    ///
    /// * `routes` - A vector of path and route pairs to mount
    fn mount_routes(self, routes: Vec<(&'static str, Vec<rocket::Route>)>) -> Self;
}

impl RocketExt for Rocket<Build> {
    fn mount_routes(self, routes: Vec<(&'static str, Vec<rocket::Route>)>) -> Self {
        let mut rocket = self;
        for (path, routes) in routes {
            println!("Mounting routes at {}", path);
            rocket = rocket.mount(path, routes);
        }
        rocket
    }
}

/// Global singleton instance of the cluster manager
/// Manages node discovery and peer connections
lazy_static! {
    static ref CLUSTER_MANAGER: Arc<RwLock<ClusterManager>> = {
        let state = format!("{}:{}", SERVER_CONFIG.address, SERVER_CONFIG.port);

        let bind1 = &state;
        let bind = bind1.clone();
        let state = SharedState::new(bind.into());
        let shared_state = Arc::new(RwLock::new(state));
        Arc::new(RwLock::new(ClusterManager::new(shared_state)))
    };
}

/// Message format for cluster status API responses
#[derive(Debug, Serialize, Deserialize)]
struct ClusterStatusMessage {
    /// Current role of the node (leader/follower)
    node_roles: String,
    /// List of nodes in the cluster
    cluster_nodes: Vec<NodeInfo>,
}

/// Standard API response format for cluster operations
#[derive(Serialize, Deserialize)]
struct ApiResponse {
    /// Status of the operation ("ok" or "error")
    status: String,
    /// Response message containing cluster information
    message: ClusterStatusMessage,
}

impl ClusterManager {
    /// Discovers and connects to peer nodes in the cluster
    ///
    /// # Arguments
    ///
    /// * `config` - Server configuration containing instance information
    /// * `my_port` - Current node's port to avoid self-connection
    ///
    /// # Returns
    ///
    /// Result indicating success or failure of the discovery process
    pub async fn discover_peers(&self, config: &ServerConfig, my_port: u16) -> Result<()> {
        let client = Client::new();

        for instance in &config.instances {
            let string = format!("{:#?}", instance);
            println!("discovered: {}", string.blue().bold());
            if instance.port == my_port {
                continue;
            }

            let node_address: Arc<str> = format!("{}:{}", instance.address, instance.port).into();
            let node_uri = format!("{}", node_address);

            match self.connect_to_peer(&client, &node_uri.clone()).await {
                Ok(_) => log::info!("Successfully connected to peer: {}", node_uri),
                Err(e) => {
                    log::warn!("Failed to connect to peer: {} {}", node_uri, e);
                    self.remove_node(node_uri.into()).await;
                }
            }
        }

        Ok(())
    }

    /// Attempts to establish a connection with a peer node
    ///
    /// # Arguments
    ///
    /// * `client` - HTTP client for making requests
    /// * `node_address` - Address of the peer node
    ///
    /// # Returns
    ///
    /// Result indicating success or failure of the connection attempt
    async fn connect_to_peer(&self, client: &Client, node_address: &str) -> Result<()> {
        let health_url = format!("http://{}/health", node_address);
        let response = client
            .get(&health_url)
            .timeout(Duration::from_secs(5))
            .send()
            .await?;

        if response.status().is_success() {
            let port = node_address
                .split(':')
                .next_back()
                .unwrap_or("80")
                .parse::<u16>()
                .unwrap_or(80);

            let node_info = NodeInfo {
                id: node_address.into(),
                address: node_address.into(),
                port,
            };

            self.register_node(node_info).await;
            Ok(())
        } else {
            Err(anyhow!("Node health check failed"))
        }
    }
}

/// Health check endpoint to verify node status
///
/// # Returns
///
/// JSON response with basic health status
#[get("/health")]
async fn health_check() -> rocket::serde::json::Json<ApiResponse> {
    rocket::serde::json::Json(ApiResponse {
        status: "ok".to_string(),
        message: ClusterStatusMessage {
            node_roles: "unknown".to_string(),
            cluster_nodes: vec![],
        },
    })
}

/// Cluster status endpoint providing detailed information about the cluster
///
/// # Arguments
///
/// * `state` - Shared state containing leadership information
/// * `cluster` - Cluster manager containing node information
///
/// # Returns
///
/// JSON response with cluster status details
#[get("/cluster/status")]
async fn cluster_status(
    state: &rocket::State<Arc<RwLock<SharedState>>>,
    cluster: &rocket::State<Arc<RwLock<ClusterManager>>>,
) -> rocket::serde::json::Json<ApiResponse> {
    let state = state.read().await;
    let nodes = cluster.read().await;

    let response = ApiResponse {
        status: "ok".to_string(),
        message: ClusterStatusMessage {
            node_roles: if state.is_leader {
                "leader".to_string()
            } else {
                "follower".to_string()
            },
            cluster_nodes: nodes.get_nodes().await,
        },
    };

    rocket::serde::json::Json(response)
}

/// Main entry point for the OmniOrchestrator server
///
/// Initializes the server components in the following order:
/// 1. Server configuration and logging
/// 2. Database connection
/// 3. Schema verification and optional migration
/// 4. Cluster management and peer discovery
/// 5. Leader election
/// 6. API route mounting and server start
#[rocket::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let port = SERVER_CONFIG.port;
    println!("Starting server on port {}", port);
    env::set_var("RUST_LOG", "trace");

    // Setup logging
    let file = File::create(format!("cluster-{}.log", port))?;
    Builder::new()
        .target(Target::Pipe(Box::new(file)))
        .filter_level(log::LevelFilter::Info)
        .format(|buf, record| {
            let style = buf.style();
            // Get default style
            let style = buf.default_level_style(record.level());
            writeln!(
                buf,
                "{}: {}",
                record.level(),
                style.value(format!("{}", record.args()))
            )
        })
        .init();

    // Initialize database pool
    println!("Connecting to database...");
    let database_url = env::var("DATABASE_URL")
        .unwrap_or_else(|_| "mysql://root:root@localhost:4001/omni".to_string());

    println!("Database URL: {}", database_url);
    println!("Initializing database connection pool...");
    let pool = MySqlPool::connect(&database_url)
        .await
        .expect("Failed to connect to MySQL database");

    // Initialize metadata system properly with mutex protection
    println!("Initializing metadata system...");
    db::v1::queries::metadata::initialize_metadata_system(&pool).await?;

    // Check database schema version and update if necessary
    let target_version = "1";
    let current_version = db::v1::queries::metadata::get_meta_value(&pool, "omni_schema_version")
        .await
        .unwrap_or_else(|_| "0".to_string());

    if current_version != target_version {
        println!("Current schema version: {}", current_version);
        println!("Target schema version: {}", target_version);
        println!("Type 'confirm' to update schema version:");

        let mut input = String::new();
        std::io::stdin().read_line(&mut input)?;

        if input.trim() == "confirm" {
            // Initialize database schema
            println!("Initializing database schema...");
            match db::init_schema(1, &pool).await {
                Ok(_) => {
                    println!("Database schema initialized");
                    db::v1::queries::metadata::set_meta_value(
                        &pool,
                        "omni_schema_version",
                        target_version,
                    )
                    .await
                    .expect("Failed to set meta value")
                }
                Err(e) => println!("Failed to initialize database schema: {:?}", e),
            };

            // Initialize sample data for the schema
            println!("initializing sample data...");
            match db::sample_data(&pool).await {
                Ok(_) => println!("Sample data initialized"),
                Err(e) => println!("Failed to initialize sample data: {:?}", e),
            };
        } else {
            println!("Schema update cancelled");
            return Ok(());
        }
    }

    // Initialize node state and cluster management
    let node_id: Arc<str> =
        format!("{}:{}", SERVER_CONFIG.address.clone(), SERVER_CONFIG.port).into();
    let shared_state: Arc<RwLock<SharedState>> =
        Arc::new(RwLock::new(SharedState::new(node_id.clone())));

    // Start peer discovery in background task
    tokio::task::spawn({
        let cluster_manager = CLUSTER_MANAGER.clone();
        let server_config = SERVER_CONFIG.clone();
        async move {
            loop {
                if let Err(e) = cluster_manager
                    .read()
                    .await
                    .discover_peers(&server_config, port)
                    .await
                {
                    log::error!("Failed to discover peers: {e}");
                }
                tokio::time::sleep(tokio::time::Duration::from_millis(2000)).await;
            }
        }
    });

    // Initialize and start leader election
    let leader_election = LeaderElection::new(node_id, shared_state.clone());

    // Define routes to mount
    let routes = vec![("/", routes![health_check]), ("/api/v1", api::v1::routes())];

    // Build, configure and launch the Rocket server
    let _rocket = rocket::build()
        .configure(rocket::Config {
            port,
            address: std::net::IpAddr::V4(std::net::Ipv4Addr::new(0, 0, 0, 0)),
            ..Default::default()
        })
        .manage(pool) // Add database pool to Rocket's state
        .manage(shared_state)
        .manage(CLUSTER_MANAGER.clone())
        .mount_routes(routes)
        .launch()
        .await?;
    Ok(())
}
/home/runner/work/OmniOrchestrator/OmniOrchestrator/src/state.rs:

use std::sync::Arc;

use serde::{Deserialize, Serialize};
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SharedState {
    pub node_id: Arc<str>,
    pub is_leader: bool,
    pub cluster_size: usize,
    pub leader_id: Option<Arc<str>>,
}

impl SharedState {
    pub fn new(node_id: Arc<str>) -> Self {
        Self {
            node_id,
            is_leader: false,
            cluster_size: 1,
            leader_id: None,
        }
    }
}
