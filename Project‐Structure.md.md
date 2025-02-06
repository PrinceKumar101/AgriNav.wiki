# 📄 General Project Structure 

```text
/xampp/htdocs/ca2-project/  (Main Project Folder)
│── /public/             (Frontend - Exposed to the User)
│    ├── /assets/        (Static files like CSS, JS, images)
│    │    ├── /css/      (Stylesheets)
│    │    │    ├── style.css
│    │    ├── /js/       (JavaScript files)
│    │    │    ├── script.js
│    │    ├── /images/   (Images and media files)
│    ├── index.php       (Public homepage)
│    ├── login.php       (Login form - frontend part)
│    ├── register.php    (Registration form - frontend part)
│    ├── dashboard.php   (User's dashboard - needs authentication)
│── /backend/            (Backend - Not Exposed to Users)
│    ├── /database/      (Database connection, migrations)
│    │    ├── db_connect.php  (Database connection file)
│    ├── /includes/      (Reusable backend scripts)
│    │    ├── auth.php   (User authentication logic)
│    │    ├── functions.php  (Helper functions)
│    ├── process_login.php   (Handles login form submission)
│    ├── process_register.php (Handles registration form submission)
│── /config/             (Configuration files)
│    ├── config.php      (Global settings like database credentials)
│
```
# Project Directory Structure Explanation

## `/public/` (Frontend - Exposed to Users)
- **Purpose**: Contains all files that users interact with directly.
- **Contents**:
  - HTML files
  - CSS files
  - JavaScript files
  - Media files (images, videos, etc.)
- **Note**: Only public-facing files should be placed here. These are accessible via the browser.

## `/backend/` (Backend - Not Exposed to Users)
- **Purpose**: Handles server-side logic and operations.
- **Contents**:
  - PHP scripts (e.g., login processing, registration handling)
  - Database connection files
- **Note**: Files in this folder should **not** be directly accessible via a browser. They handle business logic, authentication, and database interactions.

## `/config/` (Configuration Files)
- **Purpose**: Stores reusable configuration files.
- **Contents**:
  - Database credentials
  - Other settings that may be needed across the backend.
- **Note**: Keep sensitive information (like database passwords) secure and avoid exposing this folder.



---