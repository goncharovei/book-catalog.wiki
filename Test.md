The project includes two types of tests:

- **PHPUnit** — unit and feature tests.
- **Laravel Dusk** — browser tests.

Run them inside the `app` container:

```bash
docker compose exec app php artisan test
docker compose exec app php artisan dusk