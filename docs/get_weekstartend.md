
# get_weekstartend
___
Get the week start and end from the datetime or date string from MySQL.

### Description
___

```php
get_weekstartend ( string $mysqlstring, int|string $start_of_week = '' ) : array
```

### Parameters
___
#### mysqlstring
> **Required.** *(string)* Date or datetime field type from MySQL.
#### start_of_week
> **Optional.** *(int|string)* Start of the week as an integer.  **Default: ''**

### Returns
___
*(array)* Keys are 'start' and 'end'.

### Changelog
___

|Version|Description|
|---|---|
|0.71|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)