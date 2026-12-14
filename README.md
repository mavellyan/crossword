# Crossword Web Application

A full-stack web application for creating, publishing and solving crossword puzzles. The project was developed as a bachelor thesis using Laravel, Vue.js and MySQL.

Users can browse and filter published crosswords, solve them as a guest or with a registered account, and create traditional or free-form crossword layouts. Registered attempts are timed and saved automatically, allowing a crossword to be continued or abandoned later.

## Main features

- Assisted and free-form crossword creation
- Horizontal and vertical word placement with intersection validation
- Clue and topic management
- Crossword filtering by title, topic, difficulty, creator and solving status
- Timed solving attempts with automatic progress saving
- Resume, abandon and complete attempt states
- Guest solving
- User profiles containing created crosswords and latest attempts
- Administrative interface for managing users, crosswords and clues
- Responsive user interface
- Backend and frontend automated tests

## Technology stack

### Backend

- PHP 8.2 or newer
- Laravel
- Laravel Sanctum
- MySQL or MariaDB
- Composer

### Frontend

- Vue.js 3
- Pinia
- Vue Router
- Axios
- Bootstrap
- Vite
- Vitest and Vue Test Utils

## Requirements

Install the following tools before running the application locally:

- Git
- PHP 8.2+
- Composer 2
- MySQL 8+ or a compatible MariaDB version
- Node.js 20+ and npm

The project can also be run with a local development package such as XAMPP, provided that PHP, MySQL and the required PHP extensions are enabled.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/mavellyan/crossword.git
cd crossword
```

### 2. Configure the backend

```bash
cd backend
composer install
```

Create the Laravel environment file:

```bash
cp .env.example .env
php artisan key:generate
```

On Windows Command Prompt, use this instead of `cp`:

```bat
copy .env.example .env
```

Create an empty MySQL database and configure these values in `backend/.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=crossword
DB_USERNAME=root
DB_PASSWORD=
```

Run the migrations and seed the initial data:

```bash
php artisan migrate --seed
```

Start the backend development server:

```bash
php artisan serve
```

The Laravel API will normally be available at `http://127.0.0.1:8000`.

### 3. Configure the frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite will display the URL of the frontend development server, normally `http://localhost:5173`.

If the frontend API address is configurable, make sure that the environment variable used by the Axios configuration points to the local Laravel server. Do not add production credentials or secret keys to a frontend environment file.

## Running the tests

Backend tests:

```bash
cd backend
php artisan test
```

Frontend tests:

```bash
cd frontend
npm run test
```

## Production build

Create an optimized frontend build with:

```bash
cd frontend
npm run build
```

The generated files are placed in the Vite output directory. In the deployed version of this project, the production frontend assets are served from Laravel's `backend/public` directory.

For a production Laravel installation, configure the production `.env`, install optimized dependencies, run the migrations and cache the configuration:

```bash
cd backend
composer install --no-dev --prefer-dist --optimize-autoloader
php artisan migrate --force
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
```

## Project structure

```text
crossword/
├── backend/     Laravel application, REST API, database migrations and tests
└── frontend/    Vue application, Pinia stores, pages, components and tests
```

## Important notes

- Never commit `.env` files, API tokens, passwords or other secrets.
- Use a separate database for automated tests.
- The application must be served through HTTPS in production.
- Database migrations should be run after pulling a version that contains schema changes.

## Purpose

This repository is an academic thesis project demonstrating full-stack web development, relational data modelling, crossword layout validation, persistent and concurrent solving attempts, authorization, automated testing and production deployment.
