
# WC_Order::set_date_completed
___
Set date completed.

### Description
___

```php
public WC_Order,set_date_completed ( $date = NULL, string|integer|null $undefined = NULL )
```

### Parameters
___
#### date
> **Required.**
#### undefined
> **Required.** *(string|integer|null)* UTC timestamp, or ISO 8601 DateTime. If the DateTime string has no timezone or offset, WordPress site timezone will be assumed. Null if their is no date.

### Throws
___
<dl>
<dt>WC_Data_Exception</dt><dd>Throws exception when invalid data is found.</dd>
</dl>
