
# \Faker\Provider\DateTime
___



## Synopsis
___

```php
namespace Faker\Provider;

class DateTime extends Base {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public amPm ( \DateTime|int|string $max = 'now' ) : string { }
  public century (  ) : string { }
  public date ( string $format = 'Y-m-d', \DateTime|int|string $max = 'now' ) : string { }
  public dateTime ( \DateTime|int|string $max = 'now', string $timezone = NULL ) : \DateTime { }
  public dateTimeAD ( \DateTime|int|string $max = 'now', string|null $timezone = NULL ) : \DateTime { }
  public dateTimeBetween ( \DateTime|string $startDate = '-30 years', \DateTime|string $endDate = 'now', string|null $timezone = NULL ) : \DateTime { }
  public dateTimeInInterval ( \DateTime|string $date = '-30 years', string $interval = '+5 days', string|null $timezone = NULL ) : \DateTime { }
  public dateTimeThisCentury ( \DateTime|int|string $max = 'now', string|null $timezone = NULL ) : \DateTime { }
  public dateTimeThisDecade ( \DateTime|int|string $max = 'now', string|null $timezone = NULL ) : \DateTime { }
  public dateTimeThisMonth ( \DateTime|int|string $max = 'now', string|null $timezone = NULL ) : \DateTime { }
  public dateTimeThisYear ( \DateTime|int|string $max = 'now', string|null $timezone = NULL ) : \DateTime { }
  public dayOfMonth ( \DateTime|int|string $max = 'now' ) : string { }
  public dayOfWeek ( \DateTime|int|string $max = 'now' ) : string { }
  public getDefaultTimezone (  ) : string|null { }
  public iso8601 ( \DateTime|int|string $max = 'now' ) : string { }
  public month ( \DateTime|int|string $max = 'now' ) : string { }
  public monthName ( \DateTime|int|string $max = 'now' ) : string { }
  public setDefaultTimezone ( string $timezone = NULL ) : void { }
  public time ( string $format = 'H:i:s', \DateTime|int|string $max = 'now' ) : string { }
  public timezone (  ) : string { }
  public unixTime ( \DateTime|int|string $max = 'now' ) : int { }
  public year ( \DateTime|int|string $max = 'now' ) : string { }

}  
```



## Table of Contents
___
### Methods
___
* [amPm](Faker_Provider_DateTime~amPm)
* [century](Faker_Provider_DateTime~century)
* [date](Faker_Provider_DateTime~date) - Get a date string between January 1, 1970 and now
* [dateTime](Faker_Provider_DateTime~dateTime) - Get a datetime object for a date between January 1, 1970 and now
* [dateTimeAD](Faker_Provider_DateTime~dateTimeAD) - Get a datetime object for a date between January 1, 001 and now
* [dateTimeBetween](Faker_Provider_DateTime~dateTimeBetween) - Get a DateTime object based on a random date between two given dates. Accepts date strings that can be recognized by strtotime().
* [dateTimeInInterval](Faker_Provider_DateTime~dateTimeInInterval) - Get a DateTime object based on a random date between one given date and an interval Accepts date string that can be recognized by strtotime().
* [dateTimeThisCentury](Faker_Provider_DateTime~dateTimeThisCentury)
* [dateTimeThisDecade](Faker_Provider_DateTime~dateTimeThisDecade)
* [dateTimeThisMonth](Faker_Provider_DateTime~dateTimeThisMonth)
* [dateTimeThisYear](Faker_Provider_DateTime~dateTimeThisYear)
* [dayOfMonth](Faker_Provider_DateTime~dayOfMonth)
* [dayOfWeek](Faker_Provider_DateTime~dayOfWeek)
* [getDefaultTimezone](Faker_Provider_DateTime~getDefaultTimezone) - Gets default time zone.
* [iso8601](Faker_Provider_DateTime~iso8601) - get a date string formatted with ISO8601
* [month](Faker_Provider_DateTime~month)
* [monthName](Faker_Provider_DateTime~monthName)
* [setDefaultTimezone](Faker_Provider_DateTime~setDefaultTimezone) - Sets default time zone.
* [time](Faker_Provider_DateTime~time) - Get a time string (24h format by default)
* [timezone](Faker_Provider_DateTime~timezone)
* [unixTime](Faker_Provider_DateTime~unixTime) - Get a timestamp between January 1, 1970 and now
* [year](Faker_Provider_DateTime~year)



___

[Go back to Table of Contents](Home)