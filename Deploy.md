## Docker-based Deployment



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