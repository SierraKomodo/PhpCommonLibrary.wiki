# PclFunctions::stripExcessSpaces
Removes double/triple/etc spaces from a string

## Description
```php
public static string PclFunctions::stripExcessSpaces ( string $parString [, bool $parTrim = false ] )
```

## Parameters
### parString
The string to remove excess spaces from

### parTrim
If `TRUE`, a `trim()` function will also be executed on the result

## Return Values
Returns a string with extra spaces replaced with a single space

## Examples
### Example #1 Cleaning excess spaces from a user input
```php
// Assume `$_POST['string']` is the same for each line
echo "User input was: '" . $_POST['string'] . "'\r\n";
echo "With spaces stripped: '" . stripExcessSpaces($_POST['string']) . "'\r\n";
echo "With trim set to TRUE: '" . strpExcessSpaces($_POST['string'], true) . "'\r\n";
```

The above example will output something similar to:

```
User input was: '  This is   a string  '
With spaces stripped: '  This is a string  '
With trim set to TRUE: 'This is a string'
```
