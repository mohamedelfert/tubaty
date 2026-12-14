# Tubaty

A plain **PHP/MySQL CMS for YouTube videos**: visitors browse and watch videos by category, registered users have profiles, and an admin control panel manages videos, categories, users, comments, and messages.

## What's included

- **Video catalog** — home page shows random/latest videos with view counts; `video.php` plays a video from its YouTube link, and `category.php` browses by category.
- **Search** — `search.php` for finding videos.
- **User accounts** — registration, login, and profile pages (`register.php`, `login.php`, `profile.php`).
- **Admin control panel** (`admin_cp/`) — add/edit videos, manage categories, users, comments, and an inbox for contact messages.
- **OOP classes** — `Videos`, `Category`, `Users`, `Login`, `Register`, `Contact`, `Messages`, `Pagination`, `Upload`/`UploadImages`, and a `MysqliConnect` database wrapper.
- **AJAX helpers** under `inc/ajax`, shared header/navbar/footer includes, and Bootstrap-based assets in `libs/`.
- A MySQL dump (`cms_210.sql`) is included.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Plain PHP (OOP classes, MySQLi) |
| Frontend | HTML, CSS, JavaScript, Bootstrap |
| Database | MySQL (`cms_210.sql` dump included) |

## Getting started

### Requirements

- PHP with MySQLi extension
- MySQL
- A web server (Apache/XAMPP or PHP's built-in server)

### Installation

```bash
git clone https://github.com/mohamedelfert/tubaty.git
cd tubaty
```

1. Create a MySQL database and import `cms_210.sql`.
2. Set your database credentials in `core/config.php`.
3. Serve the project root with your web server, for example:

```bash
php -S localhost:8000
```

Then open `http://localhost:8000` for the site and `http://localhost:8000/admin_cp` for the admin panel.
