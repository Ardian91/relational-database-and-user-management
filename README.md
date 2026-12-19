# Student App Relational CRUD & User Management

### Click the thumbnail below for video documentation
[![View Project Documentation](https://github.com/user-attachments/assets/dc125eee-fdfa-476d-a54d-ce4f55e5d440)](https://drive.google.com/file/d/1O1SAxJXIYLemolzlCdsOiBhc2ccs3x2Y/view?usp=sharing)


PHP + MySQL (MySQLi) project demonstrating:
- One-to-many relationship (`majors` --> `students`) with FOREIGN KEY
- JOIN queries
- Prepared statements (SQL injection prevention)
- XSS protection with `htmlspecialchars()`
- Login with `password_hash()` / `password_verify()` + `$_SESSION`
- Role-based access (admin / staff)

## Setup

1. Clone into `C:\xampp\htdocs\student-app`
2. Start Apache + MySQL
3. In phpMyAdmin, create database `db_school` and run the SQL from the module
4. Edit `config.php` with your DB credentials
5. Open `http://localhost/student-app/seed_admin.php` once, then delete it
6. Go to `http://localhost/student-app/login.php`
   - Username: `admin`
   - Password: `admin123`

## Roles
| Action | admin | staff |
|---|---|---|
| View dashboard | Yes | Yes |
| Add / edit students | Yes | Yes |
| Delete students | Yes | NO |
| Manage users | Yes | No |
