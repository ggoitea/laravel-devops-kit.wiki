<html><head></head><body><h1>Laravel DevOps Kit</h1><blockquote><p>A reusable DevOps toolkit for Laravel projects with Docker, Make and a production-ready workflow.</p></blockquote><p><strong>Laravel DevOps Kit</strong> proporciona una estructura DevOps reutilizable para proyectos Laravel. Su objetivo es evitar repetir la configuración de Docker, Nginx, PHP, Compose, scripts, Make y CI/CD cada vez que se inicia un proyecto.</p><p>La idea es simple:</p><pre><code class="language-text">Laravel Project
      │
      ▼
Laravel DevOps Kit
      │
      ├── Docker
      ├── Docker Compose
      ├── Nginx
      ├── PHP
      ├── PostgreSQL / PostGIS
      ├── Redis
      ├── Vite
      ├── Makefile
      ├── Shell scripts
      └── GitHub Actions
</code></pre><p>El proyecto puede utilizarse tanto para <strong>nuevos proyectos Laravel</strong> como para incorporar una estructura DevOps consistente a proyectos existentes.</p><hr><h2>What does it solve?</h2><p>Configurar el entorno de desarrollo de un proyecto Laravel suele implicar repetir las mismas tareas:</p><ul><li><p>Crear <code inline="">Dockerfile</code></p></li><li><p>Configurar PHP-FPM</p></li><li><p>Configurar Nginx</p></li><li><p>Crear <code inline="">docker-compose.yml</code></p></li><li><p>Configurar PostgreSQL</p></li><li><p>Configurar Redis</p></li><li><p>Resolver permisos de archivos</p></li><li><p>Configurar Vite</p></li><li><p>Crear comandos para trabajar con Docker</p></li><li><p>Preparar scripts de inicialización</p></li><li><p>Crear el pipeline de CI/CD</p></li><li><p>Preparar el despliegue</p></li></ul><p>Laravel DevOps Kit centraliza esta configuración y permite incorporarla mediante un instalador.</p><pre><code class="language-bash">composer require --dev ggoitea/laravel-devops-kit
</code></pre><p>Después:</p><pre><code class="language-bash">php artisan devops:install
</code></pre><p>o utilizando directamente el instalador independiente:</p><pre><code class="language-bash">vendor/bin/devops-install.sh
</code></pre><hr><h1>Documentation</h1><h2>Getting Started</h2><ul><li><p>[[Installation]]</p></li><li><p>[[Project Initialization]]</p></li><li><p>[[Development Environment]]</p></li></ul><h2>Development</h2><ul><li><p>[[Docker Environment]]</p></li><li><p>[[Docker Compose]]</p></li><li><p>[[Makefile]]</p></li><li><p>[[Environment Variables]]</p></li><li><p>[[Services]]</p></li><li><p>[[Development Workflow]]</p></li></ul><h2>Production</h2><ul><li><p>[[Production Deployment]]</p></li><li><p>[[GitHub Actions]]</p></li><li><p>[[Docker Images]]</p></li><li><p>[[Docker Swarm]]</p></li></ul><h2>Advanced</h2><ul><li><p>[[Customizing the Installation]]</p></li><li><p>[[Overriding Docker Compose]]</p></li><li><p>[[Using MariaDB]]</p></li><li><p>[[Using MailHog]]</p></li><li><p>[[PostgreSQL and PostGIS]]</p></li><li><p>[[UID and GID]]</p></li><li><p>[[Troubleshooting]]</p></li></ul><hr><h1>Architecture</h1><p>The default development environment is composed of several services:</p>
Service | Purpose | Default
-- | -- | --
app | Laravel application | Yes
nginx | Web server | Yes
pgsql | PostgreSQL / PostGIS | Yes
redis | Cache, queues and sessions | Yes
mariadb | Alternative database | No
mailhog | Email catcher | No

<hr><h1>Testing</h1><p>Run the package test suite:</p><pre><code class="language-bash">composer install
composer test
</code></pre><p>The project itself should also be tested after installing or customizing the generated DevOps configuration.</p><hr><h1>License</h1><p>Laravel DevOps Kit is released under the <strong>MIT License</strong>.</p><p>See <a href="https://github.com/ggoitea/laravel-devops-kit/blob/main/LICENSE">LICENSE</a>.</p><hr><h1>Repository</h1><p>Source code:</p><p><a href="https://github.com/ggoitea/laravel-devops-kit">github.com/ggoitea/laravel-devops-kit</a></p><hr><h2>Next documentation</h2><ul><li><p>[[Installation]]</p></li><li><p>[[Development Environment]]</p></li><li><p>[[Docker Environment]]</p></li><li><p>[[Makefile]]</p></li><li><p>[[Production Deployment]]</p></li><li><p>[[GitHub Actions]]</p></li><li><p>[[Troubleshooting]]</p></li></ul></body></html># Laravel DevOps Kit

> A reusable DevOps toolkit for Laravel projects with Docker, Make and a production-ready workflow.

**Laravel DevOps Kit** proporciona una estructura DevOps reutilizable para proyectos Laravel. Su objetivo es evitar repetir la configuración de Docker, Nginx, PHP, Compose, scripts, Make y CI/CD cada vez que se inicia un proyecto.

La idea es simple:

```text
Laravel Project
      │
      ▼
Laravel DevOps Kit
      │
      ├── Docker
      ├── Docker Compose
      ├── Nginx
      ├── PHP
      ├── PostgreSQL / PostGIS
      ├── Redis
      ├── Vite
      ├── Makefile
      ├── Shell scripts
      └── GitHub Actions
```

El proyecto puede utilizarse tanto para **nuevos proyectos Laravel** como para incorporar una estructura DevOps consistente a proyectos existentes.

---

## What does it solve?

Configurar el entorno de desarrollo de un proyecto Laravel suele implicar repetir las mismas tareas:

* Crear `Dockerfile`
* Configurar PHP-FPM
* Configurar Nginx
* Crear `docker-compose.yml`
* Configurar PostgreSQL
* Configurar Redis
* Resolver permisos de archivos
* Configurar Vite
* Crear comandos para trabajar con Docker
* Preparar scripts de inicialización
* Crear el pipeline de CI/CD
* Preparar el despliegue

Laravel DevOps Kit centraliza esta configuración y permite incorporarla mediante un instalador.

```bash
composer require --dev ggoitea/laravel-devops-kit
```

Después:

```bash
php artisan devops:install
```

o utilizando directamente el instalador independiente:

```bash
vendor/bin/devops-install.sh
```

---

# Documentation

## Getting Started

* [[Installation]]
* [[Project Initialization]]
* [[Development Environment]]

## Development

* [[Docker Environment]]
* [[Docker Compose]]
* [[Makefile]]
* [[Environment Variables]]
* [[Services]]
* [[Development Workflow]]

## Production

* [[Production Deployment]]
* [[GitHub Actions]]
* [[Docker Images]]
* [[Docker Swarm]]

## Advanced

* [[Customizing the Installation]]
* [[Overriding Docker Compose]]
* [[Using MariaDB]]
* [[Using MailHog]]
* [[PostgreSQL and PostGIS]]
* [[UID and GID]]
* [[Troubleshooting]]

---

# Architecture

The default development environment is composed of several services:

| Service   | Purpose                    | Default |
| --------- | -------------------------- | ------- |
| `app`     | Laravel application        | Yes     |
| `nginx`   | Web server                 | Yes     |
| `pgsql`   | PostgreSQL / PostGIS       | Yes     |
| `redis`   | Cache, queues and sessions | Yes     |
| `mariadb` | Alternative database       | No      |
| `mailhog` | Email catcher              | No      |

The default stack can be visualized as:

```text
                    ┌─────────────────┐
                    │     Browser     │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │      Nginx      │
                    │   :8000 / :5173 │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │       App       │
                    │ Laravel + PHP   │
                    └──────┬─────┬────┘
                           │     │
             ┌─────────────┘     └─────────────┐
             │                                 │
      ┌──────▼──────┐                   ┌──────▼──────┐
      │ PostgreSQL  │                   │    Redis     │
      │  / PostGIS  │                   │              │
      └─────────────┘                   └──────────────┘
```

Optional development services:

```text
┌──────────────┐       ┌──────────────┐
│   MariaDB    │       │   MailHog    │
│   :3306      │       │   :8025      │
└──────────────┘       └──────────────┘
```

---

# Installation

## Requirements

The package requires:

* PHP `^8.2`
* Composer
* Docker
* Docker Compose

---

## Install with Composer

Recommended installation:

```bash
composer require --dev ggoitea/laravel-devops-kit
```

If the package is being consumed directly from GitHub before a stable Packagist release, add the repository to `composer.json`:

```json
{
    "repositories": [
        {
            "type": "vcs",
            "url": "https://github.com/ggoitea/laravel-devops-kit"
        }
    ]
}
```

Then:

```bash
composer require --dev ggoitea/laravel-devops-kit:dev-main
```

---

# Installing the DevOps Environment

Once the package is installed:

```bash
vendor/bin/devops-install.sh
```

The installer publishes the DevOps environment into the Laravel project.

It can generate:

```text
docker/
docker-compose.yml
docker-compose.override.yml
Dockerfile
Dockerfile.prod
Makefile
devops.sh
init.sh
.github/workflows/produccion.yml
```

The exact files depend on the version of the package and the available stubs.

---

# Laravel Artisan Installer

The package also provides an Artisan command:

```bash
php artisan devops:install
```

By default, existing files are preserved.

This makes it possible to introduce the toolkit into an existing Laravel project without automatically replacing its configuration.

To explicitly overwrite previously installed files:

```bash
php artisan devops:install --force
```

> Use `--force` carefully. Existing DevOps configuration will be replaced by the package defaults.

---

# Installing Without PHP

The standalone installer does not require PHP or Composer on the host.

If the script is available locally:

```bash
sh devops-install.sh
```

If installed through Composer:

```bash
vendor/bin/devops-install.sh
```

It can also be executed with:

```bash
devops-install.sh --force
```

This is useful when the host machine is intended to provide only Docker and the Laravel application itself runs inside containers.

---

# First Project Initialization

After installing the DevOps files, initialize the project:

```bash
make init
```

The initialization process performs the initial application setup.

It can:

1. Create `.env` from `.env.example` when necessary.
2. Install PHP dependencies.
3. Generate `APP_KEY`.
4. Install frontend dependencies.

After initialization:

```bash
make up
```

The development environment will be available through the configured services.

---

# Daily Development

The recommended workflow is to use the `Makefile` instead of manually executing Docker commands.

## Start the environment

```bash
make up
```

This starts the default services:

```text
app
pgsql
redis
nginx
```

---

## Start specific services

Services can be passed as arguments:

```bash
make up app nginx mariadb
```

For example:

```bash
make up mariadb mailhog
```

This allows additional development services to be started only when needed.

---

## Check services

```bash
make ps
```

---

## View logs

All services:

```bash
make logs
```

Specific service:

```bash
make logs pgsql
```

---

## Restart services

```bash
make restart
```

Specific services can also be provided:

```bash
make restart nginx
```

---

## Stop services

```bash
make down
```

Or:

```bash
make down nginx
```

---

# Working Inside the Application Container

Instead of executing PHP, Composer or Node directly on the host, commands can be executed inside the application container.

## Shell

```bash
make shell
```

Equivalent to:

```bash
make shell app
```

Other services:

```bash
make shell pgsql
make shell nginx
make shell redis
```

---

# Artisan

Run Artisan through the application container:

```bash
make artisan migrate
```

Examples:

```bash
make artisan migrate
make artisan migrate --seed
make artisan tinker
```

---

# Composer

Run Composer inside the application container:

```bash
make composer install
```

For example:

```bash
make composer require laravel/sanctum
```

---

# NPM

Run NPM inside the application container:

```bash
make npm install
```

Build frontend assets:

```bash
make npm run build
```

Run Vite:

```bash
make npm run dev
```

---

# Vite

When the `app` service is running, `make up` automatically starts Vite in development mode.

The dedicated command is:

```bash
make npm-dev
```

This restarts and launches the Vite development server.

---

# Development Services

## PostgreSQL

PostgreSQL is the default database.

The development stack is prepared to support PostgreSQL/PostGIS.

Use:

```bash
make up
```

Then Laravel can connect to the `pgsql` service using the Docker Compose service name.

Example:

```env
DB_CONNECTION=pgsql
DB_HOST=pgsql
DB_PORT=5432
```

---

## Redis

Redis is included by default and can be used for:

* Cache
* Sessions
* Queues
* Other Laravel Redis features

Example:

```env
REDIS_HOST=redis
REDIS_PORT=6379
```

---

## MariaDB

MariaDB is available as an optional development service.

Start it with:

```bash
make up mariadb
```

It can be used when a project needs to develop against MariaDB instead of PostgreSQL.

---

## MailHog

MailHog provides a local email catcher for development.

Start it with:

```bash
make up mailhog
```

The web interface is available on port:

```text
8025
```

This allows Laravel applications to test email delivery without sending real messages.

---

# UID and GID

One common problem with Laravel Docker environments is file ownership.

For example:

```text
Host user
    │
    ▼
Docker container
    │
    └── files created as root
```

This can result in files inside the project being owned by `root`.

Laravel DevOps Kit solves this by using the host user's:

```env
UID=1000
GID=1000
```

The installer adds these values to `.env` and `.env.example` when those files exist.

The development container can then run using the same user and group identity as the host.

This helps avoid permission problems with:

* `storage/`
* `bootstrap/cache/`
* `node_modules/`
* generated files
* Composer files

---

# Docker Compose Override

The project can use:

```text
docker-compose.override.yml
```

for local customizations.

This file is intended for machine-specific configuration and is automatically added to `.gitignore` by the installer when `.gitignore` exists.

This makes it possible to customize the local environment without modifying the shared `docker-compose.yml`.

For example:

```text
docker-compose.yml
        │
        ├── shared project configuration
        │
        ▼
docker-compose.override.yml
        │
        └── local developer configuration
```

---

# Production Workflow

Laravel DevOps Kit includes a production-oriented GitHub Actions workflow.

The workflow provides a baseline for:

```text
Git push
   │
   ▼
GitHub Actions
   │
   ├── Install dependencies
   ├── Build frontend
   ├── Run tests
   ├── Run migrations
   ├── Build Docker image
   ├── Push image to registry
   │
   ▼
Private Registry
   │
   ▼
Docker Swarm
```

The generated workflow is designed to be adapted to the infrastructure of each project.

It is **not tied to a specific cloud provider**.

---

# Production Configuration

The production workflow expects an environment named:

```text
produccion
```

Variables:

```text
REGISTRY_HOST
SSH_HOST
SSH_PORT
SSH_USER
STACK_PATH
STACK_NAME
```

Secrets:

```text
REGISTRY_PASSWORD
SSH_KEY_DEPLOY
```

The workflow also expects a self-hosted runner labelled:

```text
debian
```

and access to the required Docker/CI images.

---

# Docker Swarm

The default production workflow can deploy the application through Docker Swarm.

The deployment model is intentionally kept separate from the application itself:

```text
Laravel
   │
   ▼
Production Docker Image
   │
   ▼
Container Registry
   │
   ▼
Docker Swarm
   │
   ├── Node 1
   ├── Node 2
   └── ...
```

This allows the same Laravel application to remain independent from the infrastructure provider.

---

# Production Images

The project separates the development environment from the production image.

Development:

```text
Laravel
 + PHP
 + Composer
 + Node
 + Vite
 + Development tools
```

Production:

```text
Laravel
 + PHP-FPM
 + Application dependencies
 + Built frontend assets
```

The objective is to avoid carrying unnecessary development dependencies into production.

---

# Safety and Existing Projects

Laravel DevOps Kit is designed to be introduced into an existing Laravel project.

By default:

> Existing files are preserved.

For example, if a project already contains:

```text
docker-compose.yml
Makefile
docker/
```

the installer does not automatically replace those files.

To intentionally reset the generated files:

```bash
php artisan devops:install --force
```

or:

```bash
devops-install.sh --force
```

---

# Cleaning the Environment

To stop the environment and remove Docker volumes:

```bash
make clean
```

> **Warning:** this removes container volumes.

Data stored in development services such as PostgreSQL, Redis and MariaDB can therefore be lost.

Do not use `make clean` as a routine replacement for `make down`.

---

# Alternative: devops.sh

The toolkit also provides a shell-based interface.

Build:

```bash
./devops.sh build
```

Start:

```bash
./devops.sh up
```

Stop:

```bash
./devops.sh down
```

Logs:

```bash
./devops.sh logs
```

The `Makefile` remains the recommended interface for daily development, while `devops.sh` provides a direct shell alternative.

---

# Project Philosophy

Laravel DevOps Kit is based on a few principles.

### Repeatability

A new Laravel project should be able to obtain the same development infrastructure without manually recreating every Docker configuration.

### Convention over repetition

Common infrastructure decisions are provided as defaults instead of requiring every project to implement them independently.

### Safe adoption

The toolkit should be usable in an existing project without destroying its current configuration.

### Local and production parity

The development environment and production workflow should use the same fundamental containerization approach.

### Infrastructure independence

The production workflow provides a baseline rather than locking the application to a particular cloud provider.

### Developer experience

Common operations should be simple:

```bash
make up
make logs
make shell
make artisan migrate
make composer install
make npm run build
```

---

# Useful Commands

| Command             | Purpose                     |
| ------------------- | --------------------------- |
| `make init`         | Initialize the project      |
| `make up`           | Start default services      |
| `make down`         | Stop services               |
| `make ps`           | Show service status         |
| `make logs`         | Show logs                   |
| `make restart`      | Restart services            |
| `make clean`        | Remove services and volumes |
| `make shell`        | Open application shell      |
| `make artisan ...`  | Execute Artisan             |
| `make composer ...` | Execute Composer            |
| `make npm ...`      | Execute NPM                 |
| `make npm-dev`      | Start Vite                  |
| `make help`         | Show available commands     |

---

# Testing

Run the package test suite:

```bash
composer install
composer test
```

The project itself should also be tested after installing or customizing the generated DevOps configuration.

---

# License

Laravel DevOps Kit is released under the **MIT License**.

See [[LICENSE](https://github.com/ggoitea/laravel-devops-kit/blob/main/LICENSE)](https://github.com/ggoitea/laravel-devops-kit/blob/main/LICENSE).

---

# Repository

Source code:

[[github.com/ggoitea/laravel-devops-kit](https://github.com/ggoitea/laravel-devops-kit)](https://github.com/ggoitea/laravel-devops-kit)

---

## Next documentation

* [[Installation]]
* [[Development Environment]]
* [[Docker Environment]]
* [[Makefile]]
* [[Production Deployment]]
* [[GitHub Actions]]
* [[Troubleshooting]]