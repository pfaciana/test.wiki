
# \Faker\Provider\DateTime::dateTimeBetween
___
Get a DateTime object based on a random date between two given dates. Accepts date strings that can be recognized by strtotime().

### Description
___

```php
public dateTimeBetween ( \DateTime|string $startDate = '-30 years', \DateTime|string $endDate = 'now', string|null $timezone = NULL ) : \DateTime
```

### Parameters
___
#### startDate
> **Optional.** *(\DateTime|string)* years ago  **Default: 30**
#### endDate
> **Optional.** *(\DateTime|string)* "now"  **Default: ''**
#### timezone
> **Required.** *(string|null)* time zone in which the date time should be set  **Default: 'DateTime::$defaultTimezone, if set, otherwise the result of `date_default_timezone_get`'**

### Returns
___
*(\DateTime)*

### Examples
___
#### Example #1
```php
DateTime('1999-02-02 11:42:52')
```


### See Also
___
* [http://php.net/manual/en/timezones.php](http://php.net/manual/en/timezones.php)
* [http://php.net/manual/en/function.date-default-timezone-get.php](http://php.net/manual/en/function.date-default-timezone-get.php)



___

[Go back to \Faker\Provider\DateTime](Faker_Provider_DateTime)