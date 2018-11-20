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