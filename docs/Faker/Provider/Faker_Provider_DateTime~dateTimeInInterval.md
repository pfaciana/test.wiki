
# \Faker\Provider\DateTime::dateTimeInInterval
___
Get a DateTime object based on a random date between one given date and an interval Accepts date string that can be recognized by strtotime().

### Description
___

```php
public dateTimeInInterval ( \DateTime|string $date = '-30 years', string $interval = '+5 days', string|null $timezone = NULL ) : \DateTime
```

### Parameters
___
#### date
> **Optional.** *(\DateTime|string)* years ago  **Default: 30**
#### interval
> **Optional.** *(string)* days after  **Default: 5**
#### timezone
> **Required.** *(string|null)* time zone in which the date time should be set  **Default: 'DateTime::$defaultTimezone, if set, otherwise the result of `date_default_timezone_get`'**

### Returns
___
*(\DateTime)*

### Examples
___
#### Example #1
```php
dateTimeInInterval('1999-02-02 11:42:52', '+ 5 days')
```


### See Also
___
* [http://php.net/manual/en/timezones.php](http://php.net/manual/en/timezones.php)
* [http://php.net/manual/en/function.date-default-timezone-get.php](http://php.net/manual/en/function.date-default-timezone-get.php)



___

[Go back to \Faker\Provider\DateTime](Faker_Provider_DateTime)