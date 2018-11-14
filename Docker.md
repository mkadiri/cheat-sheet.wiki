    # backup database
    docker exec mysql /usr/bin/mysqldump -u root --password=root [DATABASE] > ~/[BACKUP_FILE].sql

    # restore database
    cat ~/[BACKUP_FILE].sql | docker exec -i mysql /usr/bin/mysql -u root --password=root [DATABASE]