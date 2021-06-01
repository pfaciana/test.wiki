
# \Faker\Provider\DateTime::dateTimeThisDecade
___


### Description
___

```php
public dateTimeThisDecade ( \DateTime|int|string $max = 'now', string|null $timezone = NULL ) : \DateTime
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
DateTime('2010-03-10 05:18:58')
```



___

[Go back to \Faker\Provider\DateTime](Faker_Provider_DateTime)