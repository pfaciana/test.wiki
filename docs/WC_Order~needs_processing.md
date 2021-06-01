
# WC_Order::needs_processing
___
See if the order needs processing before it can be completed.

### Description
___

```php
public needs_processing (  ) : bool
```

Orders which only contain virtual, downloadable items do not need admin intervention.

Uses a transient so these calls are not repeated multiple times, and because once the order is processed this code/transient does not need to persist.

### Returns
___
*(bool)*

### Changelog
___

|Version|Description|
|---|---|
|3.0.0|@since|



___

[Go back to WC_Order](WC_Order)