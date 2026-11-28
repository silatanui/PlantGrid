# Contributing

PlantGrid is a portfolio demonstration. Issues and pull requests are welcome when they keep the Northridge sample coherent and the signed-in console usable.

## Before you change anything

1. Read [README.md](README.md) and get `php artisan migrate --seed` running.
2. Sign in as `amina.okello@northridge.example` / `PlantGrid-Demo` and click through the screen you plan to change.
3. Skim [CODEBASE_STRUCTURE.md](CODEBASE_STRUCTURE.md) so the edit lands in the controller, service, or Blade file that already owns that module.

## Making a change

- Match the surrounding code. Controllers stay thin. Put repeated rules in `app/Services` or `app/Support`.
- Sample people, ticket numbers, and asset tags should stay consistent with the seeders. Do not invent a second plant.
- In-app guides belong in `app/Support/DocumentationCatalog.php`, not only in the GitHub README.
- If you change `resources/css` or `resources/js`, run `npm run build` and commit `public/build/manifest.json` plus the new hashed CSS and JS files.
- If you add a scheduler command, document it in [deploy/CRON.md](deploy/CRON.md).

## Tests

Add or extend a feature test in `tests/Feature` when the change affects permissions, a form, or assistant context.

```bash
php artisan test
```

On the author's XAMPP install:

```bat
C:\xampp\php\php.exe artisan test
```

## Pull requests

- Describe the user-visible result in the first lines.
- Say how you checked it (which account, which page, which test).
- Leave secrets out. Never commit `.env` or API keys.

## Scope to leave alone

- Do not present PlantGrid as a product of Salesforce or any other vendor.
- Do not add claims that the app controls real machinery or a live factory network.
