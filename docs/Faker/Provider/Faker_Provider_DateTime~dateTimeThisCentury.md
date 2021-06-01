
# \Faker\Provider\DateTime::dateTimeThisCentury
___


### Description
___

```php
public dateTimeThisCentury ( \DateTime|int|string $max = 'now', string|null $timezone = NULL ) : \DateTime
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
DateTime('1964-04-04 11:02:02')
```



___

[Go back to \Faker\Provider\DateTime](Faker_Provider_DateTime)