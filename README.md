# Laravel To-do App

A task-management application built with Laravel, React, TypeScript and Inertia. The repository includes authenticated task API routes and feature tests for task operations and authentication.

## What the code includes

- Task API endpoints for listing, creating, reading, updating and deleting tasks.
- Task fields for a title, description, importance, completion and due date.
- Laravel Breeze authentication and profile routes.
- A React and TypeScript frontend configured with Inertia, Vite and Tailwind CSS.
- Pest feature tests in `tests/Feature/`.

This is an application sample.

## Requirements

- PHP 8.2 or later, with the extensions required by Composer and the selected database.
- Composer.
- Node.js and npm compatible with the checked-in package lock.
- SQLite for the default local configuration, or a database configured in `.env`.

## Run locally

```sh
git clone --branch dev https://github.com/alvarengav/todo-app.git
cd todo-app
composer install
cp .env.example .env
php artisan key:generate
npm ci
```

The example environment uses SQLite. Create `database/database.sqlite` before migrating, or configure a different local database in `.env`.

```sh
php artisan migrate
php artisan serve
```

In a second terminal, run:

```sh
npm run dev
```

Open the address printed by `php artisan serve`. The API routes are declared in `routes/api.php` and require Sanctum authentication; they are not anonymous endpoints.

A Laravel Sail Compose configuration is also included for container-based development. Its service and database settings need to match the environment used for that workflow.

## Tests and checks

```sh
php artisan test
npm run lint
npm run build
```

The test configuration in `phpunit.xml` selects a database named `testing`. Configure an isolated test database before running the feature tests. The included tests cover task operations, authentication and profile behavior.

## Where to look

- `app/Http/Controllers/TaskController.php`: task operations.
- `routes/api.php`: authenticated API routes.
- `resources/js/`: frontend code.
- `tests/Feature/Task/`: task feature tests.
- `tests/Feature/Auth/`: authentication feature tests.

## Framework and attribution

The application uses [Laravel](https://laravel.com/), [Laravel Breeze](https://github.com/laravel/breeze) and [Inertia](https://inertiajs.com/). Their documentation describes the underlying frameworks; this README describes this repository's application. Preserve any applicable upstream license notices.
