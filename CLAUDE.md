# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
composer install

# Start development services (PostgreSQL + Mailpit)
docker compose up -d

# Run the Symfony dev server
symfony server:start

# Clear cache
php bin/console cache:clear

# Run all tests
php bin/phpunit

# Run a single test file
php bin/phpunit tests/path/to/YourTest.php

# Run a single test method
php bin/phpunit --filter testMethodName

# Database migrations
php bin/console doctrine:migrations:migrate
php bin/console make:migration   # generate migration from entity changes

# Process async messages
php bin/console messenger:consume async

# Symfony Maker (code generation)
php bin/console make:controller
php bin/console make:entity
php bin/console make:form
```

## Architecture

This is a **Symfony 8.0** application (PHP >= 8.4) with the following key characteristics:

**Frontend**: Uses Symfony AssetMapper (no Webpack/Encore). JavaScript is managed via `importmap.php`. Stimulus controllers live in `assets/controllers/`. Turbo (Hotwire) is enabled for SPA-like navigation.

**Database**: PostgreSQL via Doctrine ORM. Entities use PHP 8 attributes for mapping and live in `src/Entity/`. Naming strategy is `underscore_number_aware`. The messenger transport also uses Doctrine (the `messenger_messages` table) — run `php bin/console messenger:setup-transports` once after DB creation.

**Async Messaging**: Symfony Messenger with a Doctrine-backed `async` transport. Email and notifications are routed async by default. A `failed` dead-letter queue is configured. Run workers with `php bin/console messenger:consume async`.

**Mail (dev)**: Mailpit is the local SMTP catcher (`docker compose up -d`). Web UI at port 8025.

**Services**: Autowiring and autoconfiguration are enabled globally. All classes under `src/` are registered as services automatically.

**Testing**: PHPUnit 13. The test environment uses a separate `_test` database suffix. Warnings, notices, and deprecations are treated as failures.

**Environment files**: `.env` has defaults; override locally with `.env.local` (not committed). `.env.dev` and `.env.test` provide environment-specific committed defaults.
