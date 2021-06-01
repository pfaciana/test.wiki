
# WC_Logger_Interface
___
WC Logger Interface

### Description
___

Functions that must be defined to correctly fulfill logger API.

## Synopsis
___

```php
interface WC_Logger_Interface {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public add ( string $handle, string $message = 'CONSTANT1', string $level = 'WC_Log_Levels::NOTICE' ) : bool { }
  public alert ( string $message, array $context = [] ) { }
  public critical ( string $message, array $context = [] ) { }
  public debug ( string $message, array $context = [] ) { }
  public emergency ( string $message, array $context = [] ) { }
  public error ( string $message, array $context = [] ) { }
  public info ( string $message, array $context = [] ) { }
  public log ( string $level, string $message, array $context = [] ) { }
  public notice ( string $message, array $context = [] ) { }
  public warning ( string $message, array $context = [] ) { }

}  
```



## Table of Contents
___
### Methods
___
* [add](WC_Logger_Interface~add) - Add a log entry.
* [alert](WC_Logger_Interface~alert) - Adds an alert level message.
* [critical](WC_Logger_Interface~critical) - Adds a critical level message.
* [debug](WC_Logger_Interface~debug) - Adds a debug level message.
* [emergency](WC_Logger_Interface~emergency) - Adds an emergency level message.
* [error](WC_Logger_Interface~error) - Adds an error level message.
* [info](WC_Logger_Interface~info) - Adds a info level message.
* [log](WC_Logger_Interface~log) - Add a log entry.
* [notice](WC_Logger_Interface~notice) - Adds a notice level message.
* [warning](WC_Logger_Interface~warning) - Adds a warning level message.


### Changelog
___

|Version|Description|
|---|---|
|3.0.0|@version|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)