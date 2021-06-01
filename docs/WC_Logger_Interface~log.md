
# WC_Logger_Interface::log
___
Add a log entry.

### Description
___

```php
public WC_Logger_Interface,log ( $level, $message, $context = [], string $undefined = NULL, string $undefined = NULL, array $undefined = NULL )
```

### Parameters
___
#### level
> **Required.**
#### message
> **Required.**
#### context
> **Optional.**   **Default: []**
#### undefined
> **Required.** *(string)* One of the following: 'emergency': System is unusable. 'alert': Action must be taken immediately. 'critical': Critical conditions. 'error': Error conditions. 'warning': Warning conditions. 'notice': Normal but significant condition. 'info': Informational messages. 'debug': Debug-level messages.
#### undefined
> **Required.** *(string)* Log message.
#### undefined
> **Optional.** *(array)* Additional information for log handlers.  **Default: []**