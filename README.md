# Home Maintenance Request Management System

A Laravel application for creating and tracking home maintenance requests.

## Features

- User management with roles (admin, technician, client)
- Create, update and track maintenance requests (new, in progress, completed)
- Progress notes on requests
- REST API endpoints

## Built with

PHP, Laravel 8, MySQL, Laravel Sanctum, spatie/laravel-permission, Blade, Bootstrap

## Run locally

```bash
composer install
cp .env.example .env
php artisan key:generate
# set your database credentials in .env
php artisan migrate
npm install && npm run dev
php artisan serve
```

## Author

**Hamza Abu Hatab** - [GitHub](https://github.com/hamzahatab)
