## Deploy

Need to execute next steps. 
1. `git clone https://github.com/goncharovei/book-catalog.git`
2. `composer install`
3. `npm install`
4. `npm run build`
5. `copy .env.example .env`
6. `php artisan key:generate`
7. Create MySQL Database.
8. Edit ".env" file. Don't forget to set PUBLISHER_DEFAULT_PASSWORD and APP_ADMIN_EMAIL parameters.
9. `php artisan migrate`
10. `php artisan db:seed`. Repeat as many times as necessary.
11. `php artisan test`
12. `php artisan dusk`