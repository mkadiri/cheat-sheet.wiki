```
# create database if it doesn't exist
php bin/console doctrine:database:create --env=prod --if-not-exists

# create/edit entity
php bin/console make:entity

# create doctrine relationship property
php bin/console make:entity
select field type -> relation

choose relationship type
What type of relationship is this?
 ------------ --------------------------------------------------------------------- 
  Type         Description                                                          
 ------------ --------------------------------------------------------------------- 
  ManyToOne    Each AdEntity relates to (has) one UserEntity.                       
               Each UserEntity can relate/has to (have) many AdEntity objects       
                                                                                    
  OneToMany    Each AdEntity relates can relate to (have) many UserEntity objects.  
               Each UserEntity relates to (has) one AdEntity                        
                                                                                    
  ManyToMany   Each AdEntity relates can relate to (have) many UserEntity objects.  
               Each UserEntity can also relate to (have) many AdEntity objects      
                                                                                    
  OneToOne     Each AdEntity relates to (has) exactly one UserEntity.               
               Each UserEntity also relates to (has) exactly one AdEntity.          
 ------------ --------------------------------------------------------------------- 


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