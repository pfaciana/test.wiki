
# WC_Logger_Interface::log
___
Add a log entry.

### Description
___

```php
public log ( string $level, string $message, array $context = [] )
```

### Parameters
___
#### level
> **Required.** *(string)* One of the following: 'emergency': System is unusable. 'alert': Action must be taken immediately. 'critical': Critical conditions. 'error': Error conditions. 'warning': Warning conditions. 'notice': Normal but significant condition. 'info': Informational messages. 'debug': Debug-level messages.
#### message
> **Required.** *(string)* Log message.
#### context
> **Optional.** *(array)* Additional information for log handlers.  **Default: []**


___

[Go back to WC_Logger_Interface](WC_Logger_Interface)