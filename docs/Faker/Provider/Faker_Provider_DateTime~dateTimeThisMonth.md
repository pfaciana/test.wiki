
# \Faker\Provider\DateTime::dateTimeThisMonth
___


### Description
___

```php
public dateTimeThisMonth ( \DateTime|int|string $max = 'now', string|null $timezone = NULL ) : \DateTime
```

### Parameters
___
#### max
> **Optional.** *(\DateTime|int|string)* maximum timestamp used as random end limit  **Default: 'now'**
#### timezone
> **Required.** *(string|null)* time zone in which the date time should be set  **Default: 'DateTime::$defaultTimezone, if set, otherwise the result of `date_default_timezone_get`'**

### Returns
___
*(\DateTime)*

### Examples
___
#### Example #1
```php
DateTime('2011-10-05 12:51:46')
```



___

[Go back to \Faker\Provider\DateTime](Faker_Provider_DateTime)