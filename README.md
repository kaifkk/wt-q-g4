# wt-q-g4
# MediaFTP

A simple media-sharing web application built with **plain PHP, MySQL, HTML, CSS and JavaScript** (no frameworks, no Composer, no npm). Visitors can browse, search and download media files without an account, and request content that is missing. Admins and moderators manage the library through role-based dashboards.

## Features

### Public visitors (no login required)
- Home page showing the **most downloaded** content
- **Live search** by title/description with a **category filter** (AJAX)
- Download files (download counter is tracked)
- **Request missing content** (title, category, message), stored with the requester's IP

### Moderators
- Dashboard with stats and pending request count
- Upload, view and delete content
- View content requests and update their status (`pending`, `fulfilled`, `rejected`)

### Admins
- Dashboard with site statistics
- Full content management: upload, edit, delete
- Manage moderators (list and delete)

### Accounts
- Registration and login with hashed passwords (`password_hash`)
- "Remember me" token
- Profile page: update name, email, profile picture and password
- Client-side and server-side form validation, plus live email availability check

## Tech Stack

| Layer     | Technology                              |
|-----------|-----------------------------------------|
| Backend   | PHP 7.4+ (procedural, `mysqli`)         |
| Database  | MySQL / MariaDB                         |
| Frontend  | HTML, CSS, vanilla JavaScript           |
| Server    | Apache (XAMPP) or PHP built-in server   |

## Project Structure

```
wt-q-g4-main/
├── database.sql              # Database schema
├── README.md
└── app/
    ├── index.php             # Public home page
    ├── config/               # App config
    ├── core/                 # DB connection, session, validation, role gates
    ├── controllers/          # Request handlers (admin/, moderator/, auth, search, requests)
    ├── models/               # Database queries
    ├── views/                # Pages (login, register, profile, admin/, moderator/)
    └── public/assets/        # css/, js/, icons/, uploads/
```

## Database

Database name: `mediahub`

| Table              | Purpose                                                        |
|--------------------|----------------------------------------------------------------|
| `users`            | Accounts (`role`: `admin` or `moderator`), profile picture, remember token |
| `categories`       | Content categories (supports `parent_id` for nesting)          |
| `contents`         | Uploaded media (title, description, file path, download count) |
| `content_requests` | Public content requests with status                            |

## Getting Started (XAMPP)

### Prerequisites
- [XAMPP](https://www.apachefriends.org/) (Apache + PHP + MySQL) or any equivalent stack
- PHP `mysqli` extension enabled (default in XAMPP)

### Installation

1. **Start Apache and MySQL** from the XAMPP Control Panel.

2. **Copy the project** into `htdocs` so the path looks like:
   ```
   C:\xampp\htdocs\wt-q-g4-main\app\index.php
   ```

3. **Import the database**
   - Open `http://localhost/phpmyadmin`
   - Go to **Import**, choose `database.sql`, click **Go**

4. **Add some categories** (SQL tab in phpMyAdmin, `mediahub` database):
   ```sql
   INSERT INTO categories (name) VALUES ('Movies'), ('Software'), ('TV Series'), ('Games');
   ```

5. **Create the uploads folder** if it doesn't exist:
   ```
   app/public/assets/uploads/contents/
   ```
   Make sure it is writable by the web server.

6. **Open the app**
   - Home: `http://localhost/wt-q-g4-main/app/index.php`
   - Register: `http://localhost/wt-q-g4-main/app/views/register.php` (choose the **Admin** or **Moderator** role)
   - Login: `http://localhost/wt-q-g4-main/app/views/login.php`

### Alternative: PHP built-in server

```bash
mysql -u root -p < database.sql
cd app
php -S localhost:8000
```
Then visit `http://localhost:8000`.

## Configuration

Database credentials are set in `app/core/database.php`:

```php
mysqli_connect('localhost', 'root', '', 'mediahub');
```

Change the host, user, password or database name there if your MySQL setup differs (XAMPP's default is user `root` with an empty password).

## Usage Guide

1. Register an **admin** account and log in.
2. Open **Dashboard** from the navbar.
3. Upload content under **Upload Content** (pick a category and file).
4. Return to the home page to see it listed, searchable and downloadable.
5. Submit a test request from the home page, then log in as a **moderator** to review it under **View Requests**.

## Known Limitations / Notes

- The registration form lets anyone choose the `admin` role. This is fine for a demo but should be restricted before any real deployment.
- Database credentials are hard-coded (no environment variables).
- Uploaded files are stored on the local filesystem, so the app needs a host with a persistent disk (it will not work as-is on serverless platforms such as Vercel).
- `display_errors` is enabled in `index.php` for development.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Database Connection Failed` | Check MySQL is running and the credentials in `core/database.php` |
| Apache won't start | Port 80 is in use; stop the other program or change Apache's port |
| Upload fails | Ensure `app/public/assets/uploads/contents/` exists and is writable |
| Blank page | Check `C:\xampp\apache\logs\error.log` for PHP errors |
| Categories dropdown empty | Insert rows into the `categories` table (step 4) |

## License

This project was built for educational purposes (Web Technologies course project).
