# The [`PclExceptionWithCode`](https://github.com/SierraKomodo/PhpCommonLibrary/blob/master/src/PclExceptionWithCode.php) class

## Introduction

The PclExceptionWithCode class provides an extendable exception intended to allow defining and using error codes
specific to the exception's scope.

This class extends [\Exception](http://php.net/manual/en/class.exception.php)

## Class synopsis

```php
PclExceptionWithCode extends \Exception {
    /* Constants */
    const int ERR_UNDEFINED = -1

    /* Inherited Properties */
    protected int $code ;
    protected string $file ;
    protected int $line ;
    protected string $message ;

    /* Methods */
    public void __construct ( [ string $message = "" [, integer $code = self::ERR_UNDEFINED [, Exception $previous = null ]]] )

    /* Inherited Methods */
    final public string Exception::getMessage ( void )
    final public Throwable Exception::getPrevious ( void )
    final public mixed Exception::getCode ( void )
    final public string Exception::getFile ( void )
    final public int Exception::getLine ( void )
    final public array Exception::getTrace ( void )
    final public string Exception::getTraceAsString ( void )
    public string Exception::__toString ( void )
    final private void Exception::__clone ( void )
}
```

## Changelog
| Version | Description |
| ----------- | ----------- |
| [v1.0.0](https://github.com/SierraKomodo/PhpCommonLibrary/releases/tag/v1.0.0) | `PclExceptionWithCode::Class` introduced |

## Table of Contents
* [PclExceptionWithCode::__construct()](API-PclExceptionWithCode::__construct()) - Construct a new `PclExceptionWithCode` object

## Usage
As an API developer, this class can be extended to provide exception classes that include a set of pre-defined error
code constants. These error codes are intended to allow easier parsing of specific types of exceptions without needing
to define and manage several exception classes. The message property is reserved for a user-readable description of what
caused the exception to be thrown. The [`INILib\IniFileException`](https://github.com/SierraKomodo/INILib/blob/master/src/IniFileException.php)
class from the IniLib library makes a good example.

As a developer including an API that utilizes exceptions with codes, your Try-Catch blocks should attempt to catch the
APIs extended exception, then use the defined error codes to determine how to handle the error.
