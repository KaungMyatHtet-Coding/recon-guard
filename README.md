# RecoGuard

RecoGuard helps reviewers compare invoices, uploaded payment evidence and statement entries. The guest portal uses signed links for invoice access and fictional receipt submission.

## Architecture

Laravel 12 owns invoice and guest access, CSV ingestion and reconciliation. Inertia, React 18 and TypeScript provide the review workspace. Provider adapters normalize statement CSV fields. The reconciliation service compares transaction references, amounts and fees. Receipt extraction is simulated, and rule-based matches and metadata flags require human review.

## Run locally

Use PHP 8.2 or newer with PDO SQLite, Composer and Node.js. From a clean checkout in PowerShell:

```powershell
composer install
npm ci
Copy-Item .env.example .env
php artisan key:generate
New-Item -ItemType File database/database.sqlite -ErrorAction Stop
php artisan migrate
npm run build
php artisan serve --host=127.0.0.1
```

Open http://127.0.0.1:8000. Use fictional invoices, receipts and statements. No funds move through the application. Keep the checkout on loopback and review historical admin defaults before operating any reachable instance.

[Official portfolio](https://kaungmyathtet.tech/)
