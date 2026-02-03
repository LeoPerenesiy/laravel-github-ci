# Laravel CI Pipeline (GitHub Actions)

A simple, universal, and extensible CI workflow for **Laravel** projects.

Checks:
- Code style (Laravel Pint)
- Static analysis (PHPStan + Larastan)
- Automated tests (Pest **or** PHPUnit — auto-detected)
- Runs with in-memory SQLite (no external database required)

## How to Use in Your Project

1. Create file `.github/workflows/ci.yml`
2. Copy the content from [this example](.github/workflows/ci.yml)
3. Make sure the following dev dependencies are installed:

   ```bash
   composer require --dev laravel/pint nunomaduro/larastan pestphp/pest pestphp/pest-plugin-laravel --dev
   # or phpunit if you're not using Pest

4. (Optional) Add these scripts to composer.json for easier local runs:
   "scripts": {
   "cs": "pint --test",
   "phpstan": "phpstan analyse",
   "test": "pest"   // or "phpunit"
   }

## What It Does




