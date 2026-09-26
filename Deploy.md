## Docker-based Deployment

Run the following steps to deploy the project using Docker.
1. `git clone https://github.com/goncharovei/book-catalog.git`
2. `cd book-catalog`
3. `docker compose up -d --build`
4. Edit ".env" file. Don't forget to set PUBLISHER_DEFAULT_PASSWORD.
5. `php artisan db:seed`
6. `php artisan dusk:chrome-driver --detect`

Open the application: http://localhost:8080  
Open the API documentation: http://localhost:8080/swagger 

Useful commands:

```bash
docker compose up -d          # start the stack
docker compose down           # stop and remove containers
docker compose logs -f app    # follow application logs
```

### Makefile

Common commands are wrapped in a `Makefile`.  
Run `make help` to see the full list.

`make help           # list all commands`  
`make up             # start the stack`  
`make down           # stop the stack`  
`make test           # run PHPUnit`  
`...`  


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

