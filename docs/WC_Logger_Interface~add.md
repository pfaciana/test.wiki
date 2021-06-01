
# WC_Logger_Interface::add
___
Add a log entry.

### Description
___

```php
public WC_Logger_Interface,add ( $handle, constant $message = 'CONSTANT1', constant $level = 'WC_Log_Levels::NOTICE', string $undefined = NULL, string $undefined = NULL, string $undefined = NULL ) : bool
```

This is not the preferred method for adding log messages. Please use log() or any one of the level methods (debug(), info(), etc.). This method may be deprecated in the future.

### Parameters
___
#### handle
> **Required.**
#### message
> **Optional.** *(constant)*  **Default: 'CONSTANT1'**
#### level
> **Optional.** *(constant)*  **Default: 'WC_Log_Levels::NOTICE'**
#### undefined
> **Required.** *(string)* File handle.
#### undefined
> **Required.** *(string)* Log message.
#### undefined
> **Required.** *(string)* Log level.

### Returns
___
*(bool)* True if log was added, otherwise false.