```
# create database if it doesn't exist
php bin/console doctrine:database:create --env=prod --if-not-exists

# create/edit entity
php bin/console make:entity

# create controller
php bin/console make:controller

# create migrations from entities
php bin/console make:migration

# run migrations
php bin/console doctrine:migrations:migrate --no-interaction

# regenerates getters and setters
php bin/console make:entity --regenerate

# autowire after creating service class
php bin/console debug:autowiring

# services.yaml, this is where you declare services
parameters:

services:
    app.jwt_token_authenticator:
        class: App\Security\Guard\JWTTokenAuthenticator
        parent: lexik_jwt_authentication.security.guard.jwt_token_authenticator



```