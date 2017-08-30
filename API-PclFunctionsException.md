# The [`PclFunctionsException`](https://github.com/SierraKomodo/PhpCommonLibrary/blob/master/src/PclFunctionsException.php) class

## Introduction

Exception thrown by `PclFunctions`. Try-Catch blocks using `PclFunctions` should catch this exception and utilize
predefined error codes in error handling.

This class extends [PclExceptionWithCode](API-PclExceptionWithCode)

## Class synopsis

```php
PclFunctionsException extends PclExceptionWithCode {
    /* Inherited Constants */
    const int ERR_UNDEFINED = -1

    /* Inherited Properties */
    protected int $code ;
    protected string $file ;
    protected int $line ;
    protected string $message ;

    /* Inherited Methods */
    public void PclExceptionWithCode::__construct ( [ string $message = "" [, integer $code = self::ERR_UNDEFINED [, Exception $previous = null ] ] ] )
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
| [v1.0.0](https://github.com/SierraKomodo/PhpCommonLibrary/releases/tag/v1.0.0) | `PclFunctionsException::Class` introduced |

## Table of Contents
