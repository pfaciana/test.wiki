
# \Faker\Provider\DateTime::dateTime
___
Get a datetime object for a date between January 1, 1970 and now

### Description
___

```php
public dateTime ( \DateTime|int|string $max = 'now', string $timezone = NULL ) : \DateTime
```

### Parameters
___
#### max
> **Optional.** *(\DateTime|int|string)* maximum timestamp used as random end limit  **Default: 'now'**
#### timezone
> **Required.** *(string)* time zone in which the date time should be set  **Default: 'DateTime::$defaultTimezone, if set, otherwise the result of `date_default_timezone_get`'**

### Returns
___
*(\DateTime)*

### Examples
___
#### Example #1
```php
DateTime('2005-08-16 20:39:21')
```


### See Also
___
* [http://php.net/manual/en/timezones.php](http://php.net/manual/en/timezones.php)
* [http://php.net/manual/en/function.date-default-timezone-get.php](http://php.net/manual/en/function.date-default-timezone-get.php)



___

[Go back to \Faker\Provider\DateTime](Faker_Provider_DateTime)