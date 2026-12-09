# Ekattor 8 — School Management System

Ekattor 8 is a multi-school management platform built on Laravel 9. A single installation can host several schools (SaaS mode with packages and subscriptions), or run as one school with role-based panels for administrators, teachers, students, parents, accountants and librarians.

The project ships with a web installer: database import, initial session, system name and super-admin account are created from the browser, without editing code.

## Features

### Roles and panels

| Role | Panel |
| --- | --- |
| Super Admin | Schools, packages, subscriptions, addons, languages, SMTP, payment settings, frontend/website settings |
| Admin | Users, admissions, classes/sections, exams, attendance, fees, expenses, library, notices, settings |
| Teacher | Attendance, routine, syllabus, gradebook, marks, exam, feedback, messages |
| Student | Attendance, routine, subjects, syllabus, marks, gradebook, fees and payment, library, notices, messages |
| Parent | Child attendance, marks, fees, routine, notices, messages |
| Accountant | Student fees, expenses, invoices, accounting reports |
| Librarian | Books, issues, returns, library reports |

### Main modules

- **Schools and subscriptions** — multi-tenant school list, packages, pending/expired subscriptions
- **Admissions** — online and offline admission, student promotion, enrollment per session
- **Academics** — classes, sections, class rooms, departments, subjects, sessions, routines, syllabus
- **Exams and grading** — exam categories, exams, admit cards, marks, gradebooks, grades
- **Attendance** — daily student and teacher attendance, reports
- **Fees and accounting** — student fee manager, invoices, expense categories, expenses, payment history
- **Library** — books, book issues, returns
- **Communication** — noticeboard, internal messages, events, SMS via Twilio
- **Payments** — Stripe, PayPal, Razorpay, Paytm, Omnipay, offline payment
- **Localization** — phrase-based translations with a language manager
- **Mobile/API** — Sanctum-authenticated JSON API for student login, routine, attendance, subjects, syllabus, teachers, books, exams, marks, fees and profile updates

### Frontend

A public marketing site (landing page, features, FAQ, events) is included and editable from the Super Admin panel.

## Tech stack

- PHP 7.3 – 8.x, Laravel 9
- MySQL / MariaDB
- Blade templates, Bootstrap 5, jQuery, Chart.js, AmCharts
- Laravel Mix (Sass/PostCSS)
- Laravel Sanctum for API tokens
- barryvdh/laravel-dompdf for PDF exports
- Twilio SDK for SMS

## Requirements

- PHP >= 7.3 with `pdo_mysql`, `mbstring`, `openssl`, `tokenizer`, `xml`, `ctype`, `json`, `bcmath`, `fileinfo`, `curl`
- Composer 2
- MySQL 5.7+ / MariaDB 10.3+
- Node.js + npm (only if you rebuild frontend assets)
- Write access to `storage/`, `bootstrap/cache/` and `upload/`

## Installation

### 1. Dependencies

```bash
composer install
npm install && npm run prod   # optional, prebuilt assets are in public/
```

### 2. Environment

```bash
cp .env.example .env
php artisan key:generate
```

Set the database credentials in `.env` (`DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`).

### 3. Web installer

Serve the project from the `public/` directory, then open the site root. The installer runs in five steps:

1. Requirements check
2. Purchase code step (skipped when the host is `localhost` / `127.0.0.1`)
3. Database connection
4. Schema import from `public/assets/install.sql`
5. System name, timezone, current session and super-admin account

After the last step the installer rewrites the landing route to `install_ended` and the app redirects to the login page.

### 4. Manual alternative

```bash
mysql -u root -p your_db < public/assets/install.sql
php artisan migrate --seed   # optional: demo users from database/seeders
```

Demo seeders create `superadmin@example.com`, `admin@example.com` and `student@example.com` with password `1234`.

### 5. Run locally

```bash
php artisan serve
```

## Project structure

```
app/
  Helpers/CommonHelper.php     # settings, phrases, currency, grades, payment keys
  Http/Controllers/            # one controller per role + ApiController + installer
  Http/Middleware/             # role guards (superAdmin, admin, teacher, ...)
  Models/                      # Eloquent models for every module
config/                        # Laravel config
database/migrations/           # schema as migrations
database/seeders/              # demo users
public/assets/install.sql      # full schema + base data used by the installer
resources/views/               # Blade views per role, frontend, installer
resources/lang/en/             # base translation files
routes/web.php                 # all role panels
routes/api.php                 # Sanctum API
upload/                        # runtime uploads
```

## API

Base path: `/api`

- `POST /login` — returns a Sanctum token
- Authenticated (`Authorization: Bearer <token>`): `/user_details`, `/routine`, `/attendance`, `/subjects`, `/syllabus_list`, `/teacher_list`, `/book_list`, `/book_issue_list`, `/exam_list`, `/marks`, `/profile_update`, `/fee_list`, `/change_profile_photo`, `/logout`, `/account_delete`

## Notes

- `.env` is tracked in this repository with a local development key — regenerate `APP_KEY` and rotate any real credentials before deploying.
- The `upload/` and `storage/` directories need to stay writable by the web server.
- SMS, payment gateways and SMTP are configured from the Super Admin panel and stored in `global_settings`.

## License

Distributed for evaluation and development use. Ekattor is a commercial product originally published on CodeCanyon; check the original license terms before any production or commercial deployment.
