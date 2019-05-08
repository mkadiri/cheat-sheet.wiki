## PHP 7 vs PHP 5.6
- faster, twice the speed - This is due to the Zend engine being refactored and memory optimized
- type declaration - you can specify the type a function returns and types a function accepts
- intro to 4 new scalar (primitive) types int, float, string and bool.

## PHP 7
```
# nullable types start with `?`
public function getName(): ?string {
    return $this->name;
}

```

## Composer
```
# install dependency for dev
composer require --dev phpunit/phpunit
```

```
# get php.ini location used by currently installed php
php -i | grep php.ini

# check memory_limit in php and replace value
php -i | grep memory_limit
cat /etc/php7/php.ini | grep memory_limit
sed -i 's/memory_limit.*/memory_limit = 512M/' /etc/php7/php.ini

# run composer install with increased memory limit
php -d memory_limit=-1 /usr/local/bin/composer install
```