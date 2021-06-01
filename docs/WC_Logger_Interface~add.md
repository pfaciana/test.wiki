
# WC_Logger_Interface::add
___
Add a log entry.

### Description
___

```php
public add ( string $handle, string $message = 'CONSTANT1', string $level = 'WC_Log_Levels::NOTICE' ) : bool
```

This is not the preferred method for adding log messages. Please use log() or any one of the level methods (debug(), info(), etc.). This method may be deprecated in the future.

### Parameters
___
#### handle
> **Required.** *(string)* File handle.
#### message
> **Optional.** *(string)* Log message.  **Default: 'CONSTANT1'**
#### level
> **Optional.** *(string)* Log level.  **Default: 'WC_Log_Levels::NOTICE'**

### Returns
___
*(bool)* True if log was added, otherwise false.


___

[Go back to WC_Logger_Interface](WC_Logger_Interface)