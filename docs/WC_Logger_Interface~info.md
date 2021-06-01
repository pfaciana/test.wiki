
# WC_Logger_Interface::info
___
Adds a info level message.

### Description
___

```php
public info ( string $message, array $context = [] )
```

Interesting events. Example: User logs in, SQL logs.

### Parameters
___
#### message
> **Required.** *(string)* Log message.
#### context
> **Optional.** *(array)* Additional information for log handlers.  **Default: []**