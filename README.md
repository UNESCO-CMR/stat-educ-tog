# StatEduc_CRISE_CMR

## Project Overview
StatEduc is an educational statistics system designed to collect, manage, and analyze data from educational institutions. The application includes features for user authentication and authorization, school management, teacher management, data collection through questionnaires, data validation and verification, reporting and data visualization, and administrative functions for system configuration.

## Migration Plan
A comprehensive migration plan for converting the StatEduc application from its current PHP implementation to Laravel 9 and Vue 2 is available in the [stateduc_migration.md](stateduc_migration.md) file in the root directory of the project.

You can also access the migration plan through the application by:
1. Logging into the application
2. Clicking on the "Migration Plan" link in the main menu

## Directory Structure
- **StatEduc_CRISE_CMR/** - Main application directory
  - **client-side/** - Frontend code (CSS, JavaScript, images)
  - **server-side/** - Backend code (PHP classes, includes, libraries)
  - **moblogs/** - Mobile logs
  - **questionnaire/** - Questionnaire templates

## Getting Started
1. Install XAMPP or a similar PHP development environment
2. Clone this repository to your web server directory
3. Configure the database connection in `connexion.php`
4. Access the application through your web browser

## Migration Resources
- [Migration Plan](stateduc_migration.md) - Detailed plan for migrating to Laravel 9 and Vue 2
- [Migration Plan Page](StatEduc_CRISE_CMR/migration_plan.php) - Web page with information about the migration plan