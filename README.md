# HES Lab Web Profile

A Laravel-based web profile application for the **Hardware & Embedded System (HES) Laboratory**.  
This project provides a public-facing website for lab information and an admin dashboard to manage members, publications, and activities.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Data Model](#data-model)
- [Application Routes](#application-routes)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Run in Development](#run-in-development)
- [Build Frontend Assets](#build-frontend-assets)
- [Testing](#testing)
- [Admin Access](#admin-access)
- [File Upload Notes](#file-upload-notes)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Overview

This application is designed to present HES Lab information through:

- Home page with selected activities and members
- Dedicated pages for members, publications, and gallery
- Admin interface to perform CRUD operations for core content

The application uses Laravel's MVC architecture with Blade templates and a simple session-based admin gate.

## Key Features

### Public Website

- Landing page (`/`) with highlighted:
  - Activities
  - Members
  - Publication section
- Members page (`/members`)
- Publications page (`/publication`)
- Gallery page (`/gallery`)

### Admin Dashboard

- Login/logout flow
- Protected admin routes via middleware (`admin`)
- CRUD management for:
  - Members
  - Publications
  - Activities

### Data Visualization

- Member major distribution (pie chart data)
- Member intake year distribution derived from NIM (bar chart data)

## Tech Stack

- **Backend:** PHP 8.2+, Laravel 11
- **Frontend:** Blade, Bootstrap, CSS, JavaScript
- **Bundler:** Vite
- **Database:** SQLite (default in `.env.example`, configurable)
- **Testing:** PHPUnit

## Project Structure

```text
app/
  Http/
    Controllers/
      ActivityController.php
      MemberController.php
      PublicationController.php
      SiteController.php
    Middleware/
      CheckAdmin.php
  Models/
    Activity.php
    Member.php
    Publication.php
database/
  migrations/
resources/
  views/
    layout/      # Public pages
    admin/       # Admin pages
routes/
  web.php
public/
  assets/
```

## Data Model

### `members`

- `name`
- `nim`
- `major`
- `position`
- `linked`
- `github` (nullable)
- `instagram` (nullable)
- `email`
- `image` (nullable)

### `publications`

- `title`
- `author`
- `year`
- `publisher`
- `link`

### `activities`

- `name`
- `description`
- `image` (nullable)

## Application Routes

### Public Routes

- `GET /` → Homepage
- `GET /members` → Member list page
- `GET /publication` → Publication list page
- `GET /gallery` → Activity gallery page

### Authentication Routes

- `GET /login` → Admin login form
- `POST /login` → Login process
- `GET /logout` → Logout process

### Admin-Protected Routes

Under `admin` middleware:

- Members:
  - `GET /admin/members`
  - `GET /admin/members/add`
  - `POST /admin/members`
  - `GET /admin/members/{member}/edit`
  - `PUT /admin/members/{member}`
  - `DELETE /admin/members/{member}`
- Publications:
  - `GET /admin/publications`
  - `GET /admin/publications/add`
  - `POST /admin/publications`
  - `GET /admin/publications/{publication}/edit`
  - `PUT /admin/publications/{publication}`
  - `DELETE /admin/publications/{publication}`
- Activities:
  - `GET /admin/activities`
  - `GET /admin/activities/add`
  - `POST /admin/activities`
  - `GET /admin/activities/{activity}/edit`
  - `PUT /admin/activities/{activity}`
  - `DELETE /admin/activities/{activity}`

## Getting Started

### Prerequisites

Make sure you have:

- PHP 8.2+
- Composer
- Node.js 18+ and npm
- A database engine (SQLite by default)

### Installation

1. Clone the repository.
2. Install PHP dependencies:
   ```bash
   composer install
   ```
3. Install JavaScript dependencies:
   ```bash
   npm install
   ```
4. Create environment file:
   ```bash
   cp .env.example .env
   ```
5. Generate application key:
   ```bash
   php artisan key:generate
   ```
6. Create SQLite database file (if using SQLite):
   ```bash
   mkdir -p database
   touch database/database.sqlite
   ```
7. Run migrations:
   ```bash
   php artisan migrate
   ```
8. Create storage symlink for uploaded images:
   ```bash
   php artisan storage:link
   ```

### Run in Development

Run backend + queue listener + logs + Vite in one command:

```bash
composer run dev
```

Or run services manually in separate terminals:

```bash
php artisan serve
npm run dev
```

## Build Frontend Assets

```bash
npm run build
```

## Testing

Run PHPUnit tests:

```bash
php artisan test
```

## Admin Access

Current admin credential check is implemented directly in `SiteController`:

- Username: `admin`
- Password: `h3sl4b`

> For production use, replace this with proper Laravel authentication and secure credential management.

## File Upload Notes

- Member image validation uses **1:1** ratio.
- Activity image validation uses **4:3** ratio.
- Uploaded files are stored on the `public` disk (`storage/app/public`).

## Troubleshooting

- If images are not displayed, run:
  ```bash
  php artisan storage:link
  ```
- If migration fails on first setup, verify `.env` database settings.
- If admin pages redirect to login, ensure session storage is working and you are logged in.

## License

This project is open-sourced under the [MIT License](https://opensource.org/licenses/MIT).
