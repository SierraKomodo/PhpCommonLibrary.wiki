# The [`PclFunctions`](https://github.com/SierraKomodo/PhpCommonLibrary/blob/master/src/PclFunctions.php) class

## Introduction

The PclFunctions class a series of general use common functions.

## Class synopsis

```php
PclFunctions extends {
    /* Methods */
    public static mixed iif ( mixed $parCondition [, mixed $parTrue = null [, mixed $parFalse = null [, bool $parString = false ]]] )
    public static string stripExcessSpaces ( string $parString [, bool $parTrim = false )
}
```

## Changelog
| Version | Description |
| ----------- | ----------- |
| [v1.0.0](https://github.com/SierraKomodo/PhpCommonLibrary/releases/tag/v1.0.0) | `PclFunctions::Class` introduced |

## Table of Contents
* [PclFunctions::iif()](API-PclFunctions-iif()) - Emulates the functionality of `$iif()` as it exists in mSL. Serves as
an alternative to the ternary operator `?:` with the added option of strict type comparisons.
* [PclFunctions::stripExcessSpaces()](API-PclFunctions-stripExcessSpaces()) - Removes double/triple/etc spaces from a
string
