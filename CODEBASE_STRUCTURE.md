# Codebase structure

PlantGrid is a Laravel 12 app. HTTP enters through `routes/web.php`, controllers in `app/Http/Controllers`, and Blade views in `resources/views`. Most domain rules sit in `app/Services` and `app/Support`.

## Request path

1. `routes/web.php` names the route and permission middleware.
2. A controller validates input and calls a service.
3. Eloquent models in `app/Models` read and write the database.
4. Blade layouts in `resources/views/layouts/app.blade.php` draw the signed-in shell.
5. Vite bundles `resources/css/app.css` and `resources/js/app.js` into `public/build` (or `PLANTGRID_PUBLIC_PATH/build` when that env path exists).

## Folders

| Path | What lives there |
| --- | --- |
| `app/Http/Controllers` | One controller per module: helpdesk, assets, network, servers, monitoring, maintenance, docs, admin, AI, messages |
| `app/Services` | Case updates, AI context and chat, branding, live pulse, triage |
| `app/Support` | `DocumentationCatalog` (in-app guides), labels, formatting helpers |
| `app/Models` | Tickets, assets, users, alerts, servers, devices, settings |
| `app/Console/Commands` | `plantgrid:*` artisan commands used by the scheduler |
| `database/migrations` | Schema |
| `database/seeders` | Northridge Processing sample data |
| `resources/views` | Blade pages. Partials include the assistant, logo, and navigation |
| `resources/js` | Assistant, live inbox sounds, mentions, case triage, theme |
| `resources/css/app.css` | Shell, modules, and assistant styles |
| `public/build` | Committed Vite output for hosts without Node |
| `public/sounds` | Assistant open/reply cues, message cue, notification cue |
| `deploy` | cPanel `index.php`, `sync-public.sh`, and [CRON.md](deploy/CRON.md) |
| `tests/Feature` | HTTP and service checks against a migrated test database |

## Modules and main classes

| Module | Controller | Notes |
| --- | --- | --- |
| Home and auth | `HomeController`, `AuthController` | Sign-in and password reset |
| Dashboard | `DashboardController` | Open work and plant summary |
| Cases | `HelpdeskController` | Queue, my cases, notes, close from resolved |
| Assets and locations | `AssetController`, `LocationController` | Register and plant map |
| Network and servers | `NetworkController`, `ServerController` | Devices, addresses, hosts |
| Monitoring | `MonitoringController` | Simulated alerts and status |
| Maintenance, production, security, backups | matching controllers | Operational records |
| People, messages, notifications | `PeopleController`, `MessageController`, `NotificationController` | Directory and inbox |
| Documentation | `DocsController` | Renders `DocumentationCatalog` |
| Assistant | `AiController` | Chat, confirm/cancel proposals, rewrite modes |
| Admin | `AdminController` | Branding and Live Pulse settings |
| Search | `SearchController`, `MentionController` | Global search and @ / # suggestions |

## Assistant

- `OpenAiService` builds the model request. `AiContextService` snapshots live demo rows and documentation guides into that prompt.
- `resources/js/ai-assistant.js` owns the panel: transcript, scroll-to-latest, sounds, and compose actions (refine, paraphrase, shorten, clarify).
- `resources/js/live-inbox.js` polls `/inbox/live` and plays `public/sounds/message.mp3` or `notification.mp3` when a new item appears.

## Demo automation

Scheduled from `routes/console.php` (see [deploy/CRON.md](deploy/CRON.md)):

- `plantgrid:collect-metrics`
- `plantgrid:check-sla`
- `plantgrid:live-pulse`
- `plantgrid:monitoring-pulse`
- `plantgrid:refresh-demo-timeline`
- `plantgrid:prune-metrics`

## What not to commit

Do not commit `.env`, uploaded branding files under `storage/`, or local marketing scratch folders. `public/build/manifest.json` and the current hashed `app-*.css` / `app-*.js` files should be updated whenever CSS or JS changes, because production reads that manifest.
