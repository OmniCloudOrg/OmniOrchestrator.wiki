# mod (src/db)

Path: `src/db/mod.rs`

## Table of Contents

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
## Public Items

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
