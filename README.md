# Laravel Setup Skeleton

A Laravel 13 project skeleton with Docker-based development environment using Laravel Sail.

## Requirements

- Docker
- Docker Compose

## Installation

1. **Copy the `.env.example` file to `.env`:**

   ```sh
   cp .env.example .env
   ```
2. **Install Composer dependencies using Sail:**

   ```sh
   docker run --rm \
   -u "$(id -u):$(id -g)" \
   -v $(pwd):/var/www/html \
   -w /var/www/html \
   laravelsail/php84-composer:latest \
   composer install --ignore-platform-reqs
   ```
3. **Start the application using Laravel Sail:**

   ```sh
   ./vendor/bin/sail up -d
   ```
4. **Install Node.js dependencies:**

   ```sh
   ./vendor/bin/sail npm install
   ```
5. **Generate the application key:**

   ```sh
   ./vendor/bin/sail artisan key:generate
   ```
6. **Run database migrations:**

   ```sh
   ./vendor/bin/sail artisan migrate
   ```

The application will be available at `http://localhost`.

## Docker Services

This project includes the following Docker services:

- **laravel.test**: Main Laravel application container (PHP 8.3)
- **mongodb**: MongoDB Atlas Local for document storage
- **redis**: Redis for caching and queue management

### Service Ports

- Application: `80` (configurable via `APP_PORT` in `.env`)
- Vite: `5173` (configurable via `VITE_PORT` in `.env`)
- MongoDB: `27017` (configurable via `FORWARD_MONGODB_PORT` in `.env`)
- Redis: `6379` (configurable via `FORWARD_REDIS_PORT` in `.env`)

## Available Commands

### Sail Commands

- **Start the application:**

  ```sh
  ./vendor/bin/sail up -d
  ```
- **Stop the application:**

  ```sh
  ./vendor/bin/sail down
  ```
- **View logs:**

  ```sh
  ./vendor/bin/sail logs
  ```
- **Access the application container:**

  ```sh
  ./vendor/bin/sail shell
  ```
- **Run Artisan commands:**

  ```sh
  ./vendor/bin/sail artisan [command]
  ```
- **Run npm commands:**

  ```sh
  ./vendor/bin/sail npm [command]
  ```

### Testing

- **Run tests:**

  ```sh
  ./vendor/bin/sail artisan test
  ```
- **Run Pest tests:**

  ```sh
  ./vendor/bin/sail pest
  ```

### Code Quality

- **Run Laravel Pint (code formatting):**

  ```sh
  ./vendor/bin/sail pint
  ```
- **Run type checking:**

  ```sh
  ./vendor/bin/sail pao
  ```
