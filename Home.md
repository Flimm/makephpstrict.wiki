Welcome to the makephpstrict wiki!

# Things to do

## Use `strict_types=1`

```php
declare(strict_types=1);
```

Only available in PHP >= 7.0.

## Use return type declarations

```php
function tau(): float {
    return 6.28318; // works great
}
function tau_(): float {
    return "hello"; // causes runtime TypeError
}
```

# Things to avoid

## Avoid casting

```php
$my_integer = (int) "hello";
// $my_integer is now 0
$my_float = (float) "hello";
// $my_float is now 0.0
```

Casting will fail silently.

## Avoid `intval` and `floatval`

```php
$my_integer = intval("hello");
// $my_integer is now 0
$my_float = floatval("hello");
// $my_float is now 0.0
```