# SkillBridge Guinea

FYP2 platform connecting skilled tradespeople with customers in Guinea.
Laravel 12 backend with an English-default, bilingual French / English Blade frontend.

The original static design prototype is preserved in [`design/`](design/) —
its UI, copy and component styles are the reference for the Blade views.

## Stack

- **Laravel 12** on PHP 8.4 (inside Sail)
- **MySQL 8.4**
- **Laravel Sail** for Docker-based local development
- **Vite** configured for a future asset migration; the current Blade layout loads `public/assets`
- MySQL-backed sessions, cache and queues (default Laravel setup)
- GitHub Actions for tests and code style

## Repository layout

```
app/                 Laravel application code
bootstrap/           framework bootstrap
config/              configuration
database/            migrations, seeders, factories
design/              static HTML/CSS/JS design reference
docs/                setup and backend plan
public/              web root
resources/           Blade views, CSS, JS
routes/              web / console routes
tests/               PHPUnit / Pest tests
compose.yaml         Sail services (PHP 8.4 + MySQL 8.4)
```

## Local setup — Linux, macOS or WSL2

Prerequisites: Docker (or Docker Desktop), Git, PHP 8.2+ and Composer on the
host only to run the Sail shortcut.

```bash
git clone https://github.com/abuyusif01/skillbridge-guinea.git
cd skillbridge-guinea

cp .env.example .env
composer install

./vendor/bin/sail up -d
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate --seed
```

Open <http://localhost:8000>.

The Blade layout loads its CSS and JS from `public/assets`, so no frontend build is
needed for the demo. `npm install` / `npm run dev` are only needed for the planned
Vite asset migration.

> Rootless Docker on Linux: if storage or npm writes fail, run
> `chmod -R a+rwX storage bootstrap/cache`, then use
> `./vendor/bin/sail exec laravel.test npm install` once.

`migrate --seed` imports six trades and demo accounts. All demo passwords are
`password`:

| Role | Email |
|---|---|
| Admin | `admin@skillbridge.test` |
| Customer | `amadou@example.test` |
| Professional | `mamadou@example.test` |

Demo users are skipped when `APP_ENV=production`.

## What works now

- Public landing page with DB-backed trades, stats and a featured professional
- Search by trade, city and minimum rating, with paginated results that keep
  the active filters; public worker profiles with reviews
- Customer booking form, confirmation and dashboard; cancel a pending or
  accepted request
- Worker dashboard: accept, decline and complete requests; edit profile,
  service area, rate and availability
- Customer review form, one review per completed booking
- Admin dashboard: suspend/reactivate users, delete reviews, inspect bookings
- Registration for customers and professionals; login by e-mail or phone
- Password reset by e-mail link (written to the local log, see below)
- In-app notification centre with unread badge: new booking requests, accept,
  decline, completion, customer cancellation and new reviews; mark one or all
  as read
- Suspended accounts blocked at login and on active sessions
- Role middleware (`role:admin`) and policies for booking/review/cancel actions
- English default with FR/EN toggle and light/dark controls on every Blade page

The app is intended to run locally for the FYP demo. Admin worker verification,
full server-side view translation, SMS delivery and queued mail remain;
production deployment is out of scope.

### Notifications and password reset in local development

Booking events create a database notification (shown in the header bell and
`/notifications`) and send an e-mail. Password-reset links are also sent by
e-mail. The default `.env` uses `MAIL_MAILER=log`, so every message is written
to `storage/logs/laravel.log` instead of leaving the machine — open that file
to copy a reset link during a demo.

Notifications are sent synchronously so the demo works without a queue
worker. Before production, move the notification classes to `ShouldQueue` and
run `php artisan queue:work`.

Run tests inside Sail:

```bash
./vendor/bin/sail test
```

## Language

The app opens in English (`APP_LOCALE=en`). The header FR/EN toggle writes a
`skillbridge_locale` cookie; middleware applies it so server-generated labels
(trade names, statuses) follow the choice, while the existing JavaScript
dictionary swaps the static copy. A few custom validation messages are still
French and are slated for full server-side translation.

## FYP2 report

- [Final report (DOCX)](docs/report/SkillBridge_Guinea_FYP2_Final_Report.docx)
- [Final report (PDF preview)](docs/report/SkillBridge_Guinea_FYP2_Final_Report.pdf)
- [Report status and remaining placeholders](docs/report/README.md)

## Presenter guide

For the FYP demo, open [`public/presenter-guide.html`](public/presenter-guide.html) directly, or start the app
and open <http://localhost:8000/presenter-guide.html>. It contains the demo script, demo accounts, a plain-English
explanation of the stack and code layout, where the MySQL database lives, and troubleshooting steps.

## Windows

The end user runs the app locally on Windows. Two supported paths:

1. **WSL2 + Docker Desktop + Sail** — recommended, matches Linux.
2. **Laravel Herd** — native Windows PHP, quicker start, MySQL via Docker/Herd Pro
   or SQLite for a quick preview.

Full step-by-step: [`docs/windows-setup.md`](docs/windows-setup.md).

## Design reference

- Static prototype: [`design/index.html`](design/index.html)
- Live prototype: <https://pub-90fe77748578448db8dc87ca9d9ac523.r2.dev/index.html>
- FR/EN toggle and light/dark theme are in the prototype; full server-side
  localisation remains future work.

## Backend plan

See [`docs/backend-plan.md`](docs/backend-plan.md) for the domain model,
authentication plan, milestones and open decisions.

## Deployment

Production deployment is out of scope for this local FYP demo. A future
deployment would need a Linux host with MySQL 8, HTTPS, an SMTP provider and a
queue worker. Windows users only need a browser.
