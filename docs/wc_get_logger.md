
# wc_get_logger
___
Get a shared logger instance.

### Description
___

```php
wc_get_logger (  ) : WC_Logger
```

Use the woocommerce_logging_class filter to change the logging class. You may provide one of the following: - a class name which will be instantiated as `new $class` with no arguments - an instance which will be used directly as the logger In either case, the class or instance *must* implement WC_Logger_Interface.

### Returns
___
*(WC_Logger)*

### See Also
___
* WC_Logger_Interface



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)