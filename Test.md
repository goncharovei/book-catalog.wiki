The project uses **PHPUnit** for unit and feature tests.

Run them inside the `app` container:

`docker compose exec app php artisan test`

Run without Docker, from the `src` folder (after running the standard setup):

`php artisan test`
