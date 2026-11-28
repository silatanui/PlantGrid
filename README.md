# PlantGrid

[![Status](https://img.shields.io/badge/status-active-success.svg)](https://github.com/silatanui/PlantGrid)
[![GitHub Issues](https://img.shields.io/github/issues/silatanui/PlantGrid.svg)](https://github.com/silatanui/PlantGrid/issues)
[![GitHub Pull Requests](https://img.shields.io/github/issues-pr/silatanui/PlantGrid.svg)](https://github.com/silatanui/PlantGrid/pulls)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/silatanui/PlantGrid/blob/main/composer.json)

---

A manufacturing ICT operations console for a fictional plant, Northridge Processing. It covers helpdesk cases, assets, network and server records, maintenance, monitoring, messages, documentation, and a signed-in assistant. Sample data is simulated. The app does not control factory equipment or scan a live network.

Live demo: [plantgrid.tanuisila.dev](https://plantgrid.tanuisila.dev)

![PlantGrid dashboard for the Northridge Processing demo, signed in as the system administrator](docs/dashboard.png)

## Table of Contents

- [About](#about)
- [Getting Started](#getting_started)
- [Running the tests](#running_the_tests)
- [Usage](#usage)
- [Deployment](#deployment)
- [Built Using](#built_using)
- [Codebase](CODEBASE_STRUCTURE.md)
- [Contributing](CONTRIBUTING.md)
- [Authors](#authors)
- [Acknowledgements](#acknowledgements)

## About

PlantGrid is an original educational and portfolio project by Tanui Sila Kipngetich. It is not affiliated with, endorsed by, or a product of Salesforce or any other CRM vendor. The name, logo, colours, and layout belong to PlantGrid. Cases, assets, and role-based consoles are general software ideas. This codebase was written from scratch for demonstration.

After sign-in you get a plant desk: open cases, asset tags, monitoring alerts, people, and in-app guides under Documentation. A scheduled Live Pulse keeps the desk moving through 31 December 2026 when cron is running. An optional OpenAI key powers the Assistant, note rewrite, and optional Live Pulse paraphrasing.

Signed-in guides live in the app at `/docs`. This README is for people who clone the repository.

## Getting Started

These steps get a local copy running for development. See [Deployment](#deployment) for the hosted site.

### Prerequisites

- PHP 8.2 or newer (this project uses Laravel 12; Laravel 13 needs PHP 8.3)
- Composer
- Node.js and npm
- A database: SQLite is enough to try the app. The author's XAMPP setup uses MariaDB/MySQL database `plantgrid_db`

On the author's machine the source is `C:\xampp\apps\PlantGrid` and Apache serves `C:\xampp\htdocs\PlantGrid` at [http://localhost/PlantGrid](http://localhost/PlantGrid).

### Installing

Clone the repository and install PHP and front-end dependencies.

```bash
git clone https://github.com/silatanui/PlantGrid.git
cd PlantGrid
composer install
cp .env.example .env
php artisan key:generate
```

Point `.env` at a database, then migrate and seed the Northridge sample.

SQLite (default in `.env.example`):

```bash
touch database/database.sqlite
php artisan migrate --seed
```

MariaDB on XAMPP (Windows):

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=plantgrid_db
DB_USERNAME=root
DB_PASSWORD=
```

```bat
C:\xampp\php\php.exe artisan migrate --seed
```

Build the CSS and JavaScript. If `PLANTGRID_PUBLIC_PATH` in `.env` points at an existing folder (for example `C:/xampp/htdocs/PlantGrid`), Vite writes the bundle there. Otherwise it writes to `public/build`.

```bash
npm install
npm run build
```

Optional assistant and rewrite tools:

```env
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini
```

Start the app. With XAMPP, open [http://localhost/PlantGrid](http://localhost/PlantGrid) after the public files are in the htdocs folder. Otherwise:

```bash
php artisan serve
```

Sign in with any seeded account. Password for every account: `PlantGrid-Demo`

A useful first walkthrough: sign in as Grace, open case `PG-2026-0148` (packaging barcode label printer), then switch to Daniel or Faith and update it.

## Running the tests

Feature tests cover helpdesk access, documentation, branding, case close, messages, and the assistant context. They use the Laravel test database and reseed where a test calls `$this->seed()`.

```bash
php artisan test
```

On XAMPP Windows, if `php` is not on `PATH`:

```bat
C:\xampp\php\php.exe artisan test
```

One class:

```bash
php artisan test --filter=DocumentationCatalogTest
```

Coding style (Laravel Pint, not run in CI by default):

```bash
vendor/bin/pint --test
```

## Usage

| Role | Email | What you can show |
| --- | --- | --- |
| System Administrator | amina.okello@northridge.example | Branding, users, Live Pulse, full console |
| CEO | sila.tanui@northridge.example | Plant overview |
| ICT Manager | daniel.mwangi@northridge.example | Assign cases, performance |
| ICT Technician | faith.cheruiyot@northridge.example | Own and update cases |
| Department Manager | peter.kamau@northridge.example | Department work |
| General Employee | grace.wanjiku@northridge.example | Report and follow a case |
| Auditor | helen.achieng@northridge.example | Read-focused review |

Modules in the signed-in shell:

- Dashboard, Cases, Assets, Plant map (locations)
- Network, Servers, Monitoring, Maintenance, Production
- Security, Backups, Reports
- Messages, Notifications, People, Documentation
- Assistant (chat, confirm-before-action proposals, Refine / Paraphrase / Shorten / Clarify)
- Administration: Branding, Live Pulse, and related settings for admins

In-app documentation is the catalog in `app/Support/DocumentationCatalog.php`, served at `/docs`.

Live Pulse (optional, for a desk that keeps changing):

```env
PLANTGRID_LIVE_PULSE=true
```

Or turn it on under Administration → Live Pulse. Details and cron lines are in [deploy/CRON.md](deploy/CRON.md).

## Deployment

The hosted copy runs on cPanel.

- Application: `~/plantgrid_app`
- Document root: `~/plantgrid.tanuisila.dev`
- `deploy/cpanel-index.php` boots Laravel from the app directory
- `public/build` is committed so the host can serve CSS and JS without Node

After a pull that changes PHP, views, or assets:

```bash
cd ~/plantgrid_app
git pull origin main
bash deploy/sync-public.sh
```

`deploy/sync-public.sh` copies `public/` into the document root and refreshes `index.php`. Hard-refresh the browser after CSS or JS changes.

Scheduler (cPanel → Cron Jobs, once per minute). Put only the command in the Command field:

```bash
cd ~/plantgrid_app && php artisan schedule:run >> /dev/null 2>&1
```

What that schedule runs is listed in [deploy/CRON.md](deploy/CRON.md).

## Built Using

- [PHP](https://www.php.net/) 8.2
- [Laravel](https://laravel.com/) 12
- [Vite](https://vite.dev/)
- [Bootstrap](https://getbootstrap.com/) 5
- [Chart.js](https://www.chartjs.org/)
- [Lucide](https://lucide.dev/)
- MariaDB or SQLite
- Optional [OpenAI](https://platform.openai.com/) API for the assistant and rewrites

## Authors

- [Tanui Sila Kipngetich](https://github.com/silatanui) — idea and implementation

## Acknowledgements

- README shape follows the Standard template in [The Documentation Compendium](https://github.com/race2infinity/The-Documentation-Compendium).
- Laravel, Bootstrap, Chart.js, Lucide, and Vite are third-party projects used as libraries.
