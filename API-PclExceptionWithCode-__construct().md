# PclExceptionWithCode::__construct
Constructs the exception with code.

## Description
```php
public void PclExceptionWithCode::__construct ([ string $message = "" [, int $code = PclExceptionWithCode::ERR_UNDEFINED [, \Exception $previous = null ]]] )
```

Constructs the exception with code. Note the main difference from `\Exception::__construct()` is the definition of a default `$code`.

## Parameters
### message
The Exception message to throw. This should be a user readable message describing why the exception was thrown.

### code
The Exception code. This should be one of the pre-defined error code constants in your class that extends `PclExceptionWithCode`.

### previous
The previous exception used for exception chaining

## Changelog
| Version | Description |
| ----------- | ----------- |
| [v1.0.0](https://github.com/SierraKomodo/PhpCommonLibrary/releases/tag/v1.0.0) | `PclExceptionWithCode::__construct()` introduced |

## Notes
See [`\Exception::__construct()`](http://php.net/manual/en/exception.construct.php) for more details.
