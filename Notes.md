## Notes

### Token API

To get a Token, you need to log in to the publisher's cabinet using the "Login" link and click on the "Refresh" button.<br>
To log in, you can use any email from the generated publishers (db:seed) and the publisher's default password from ".env" file.

### Frontend

There are global and page-specific css and js files.

The Global files:
- `resources/css/app.css`
- `resources/js/app.js`.

The Page-specific: 
- `resources/pages/#name#/script.js `
- `resources/pages/#name#/style.css`.

Assembly and connection is done using the Vite.

### Security

The Validation, Throttle entities and [Honeypot](https://github.com/spatie/laravel-honeypot) library are used to user input control and protect against SQL, JavaScript(XSS) injections, CSRF, DDoS attacks.

### Swagger

The OpenAPI json file is located here `resources/swagger/v1/openapi.json`.

When running the project in "production", the interactive API documentation is closed by authentication.

### Tests

The code is covered with functional and browser tests.