
# WC_Order::get_date_completed
___
Get date completed.

### Description
___

```php
public WC_Order,get_date_completed ( $context = 'view', string $undefined = NULL ) : WC_DateTime|NULL
```

### Parameters
___
#### context
> **Optional.**   **Default: 'view'**
#### undefined
> **Required.** *(string)* What the value is for. Valid values are view and edit.

### Returns
___
*(WC_DateTime|NULL)* object if the date is set or null if there is no date.