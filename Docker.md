    # backup database
    docker exec mysql /usr/bin/mysqldump -u root --password=root [DATABASE] > ~/[BACKUP_FILE].sql

    # restore database
    cat ~/[BACKUP_FILE].sql | docker exec -i mysql /usr/bin/mysql -u root --password=root [DATABASE]
    
    # run doctrine migrations
    docker exec -i [CONTAINER] /var/www/site/vendor/bin/doctrine-module m:m

    # execute a bash command on a container in one line
    docker exec -ti [CONTAINER] bash -c "echo 'xdebug.remote_host = 172.17.0.1' >> /etc/php/7.1/mods-available/xdebug.ini && service apache2 reload"

```
# run mysql on docker container
docker exec -i mysql mysql <<< "CREATE DATABASE wallet_test; show databases;"
```

### clean up docker


```
docker image prune # remove dangling images


# remove volume data
docker volume prune

# remove all networks
docker network prune

# prune all
docker system prune

# remove dangling images
docker rmi $(docker images -f "dangling=true" -q) --force

# remove all images
docker rmi -f $(docker images -a -q)
```

```
# execute container with different user 
docker exec -ti --user build transaction bash 

# docker run with mount and specified user
docker run -ti -v /Users/mohammedkadiri/projects/quidco/transaction/php-app:/app -v /app/vendor --user build quay.io/maplesyrupgroup/transaction:local bash

# copy file from container to local machine
docker cp quidco-web:/app/web/public_html/static/v4/assets/images/merchant-icons.svg ~/Downloads/

```