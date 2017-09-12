Welcome to the makephpstrict wiki!

# Things to do

## Use `strict_types=1`

```php
declare(strict_types=1);
```

Only available in PHP >= 7.0. [See documentation](http://php.net/manual/en/functions.arguments.php#functions.arguments.type-declaration.strict). Note that it only affects the file where the declaration is made, it does not affect necessarily all callers of the functions.

## Use return type declarations

```php
function tau(): float {
    return 6.28318; // works great
}
function tau2(): float {
    return "hello"; // causes runtime TypeError
}
function tau3(): float {
    return "1.0"; // causes runtime TypeError, but only if caller's strict_types is 1 sadly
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

## Check for additional arguments

```php
function example( $first, $second ) {
    if ( func_num_args() > 2 ) {
        throw new Error( "Too many arguments" );
    }
    // ...
}
```