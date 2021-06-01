
# wc_delete_expired_transients
___
Delete expired transients.

### Description
___

```php
wc_delete_expired_transients (  ) : int
```

Deletes all expired transients. The multi-table delete syntax is used. to delete the transient record from table a, and the corresponding. transient_timeout record from table b.

Based on code inside core's upgrade_network() function.

### Returns
___
*(int)* Number of transients that were cleared.

### Changelog
___

|Version|Description|
|---|---|
|3.2.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)