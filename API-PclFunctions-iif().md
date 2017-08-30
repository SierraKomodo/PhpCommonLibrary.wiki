# PclFunctions::iif
Emulates the functionality of `$iif()` as it exists in mSL. Serves as an alternative to the ternary operator `?:`

## Description
```php
public static mixed PclFunctions::iif ( mixed $parCondition [, mixed $parTrue = null [, mixed $parFalse = null [, bool $parStrict = false ]]] )
```

## Parameters
### `parCondition`
The condition or variable to check.

### `parTrue`
Value to return if `TRUE`

### `parFalse`
Value to return if `FALSE`

### `parStrict`
If set to `TRUE`, `$parCondition` will be checked with strict conditionals (`=== true` instead of `== true`)

## Return Values
Returns `$parTrue` if `$parCondition` evaluates to `TRUE`, or `$parFalse` if `FALSE`.

## Examples
### Example #1 Checking if a number is even or odd
```php
<?php
$num = mt_rand(0, 100);
echo "Number {$num} is " . PclFunctions::iif($num % 2 == 0, 'even', 'odd');
```

The above example will output something similar to:

```
Number 32 is even
```

### Example #2 Strict condition checking
```php
<?php
$var = 1;
echo "Non strict comparison says this variable is: " . PclFunctions::iif($var, 'TRUE', 'FALSE') . "\r\n";
echo "Strict comparison says this variable is: " . PclFunctions::iif($var, 'TRUE', 'FALSE', true) . "\r\n";
```

The above example will output:

```
Non strict comparison says this variable is: TRUE
Strict comparison says this variable is: FALSE
```
