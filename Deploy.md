## Docker-based Deployment

Run the following steps to deploy the project using Docker.
1. `git clone https://github.com/goncharovei/book-catalog.git`
2. `cd book-catalog`
3. `docker compose up -d --build`
On the first run the entrypoint script automatically:
 3.1. creates src/.env from src/.env.example
 3.2. installs composer dependencies
 3.3. installs npm dependencies and builds frontend assets
 3.4. generates APP_KEY
 3.5. runs migrations
 3.6. fixes permissions

## Traditional Deployment

Need to execute next steps. 
1. `git clone https://github.com/goncharovei/book-catalog.git`
2. `composer install`
3. `npm install`
4. `npm run build`
5. `copy .env.example .env`
6. `php artisan key:generate`
7. Create MySQL Database.
8. Edit ".env" file. Don't forget to set PUBLISHER_DEFAULT_PASSWORD.
9. `php artisan migrate`
10. `php artisan db:seed`
11. `php artisan dusk:chrome-driver --detect`
12. `php artisan test`
13. `php artisan dusk`