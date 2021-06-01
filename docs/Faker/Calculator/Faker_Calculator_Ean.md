
# \Faker\Calculator\Ean
___
Utility class for validating EAN-8 and EAN-13 numbers


## Synopsis
___

```php
namespace Faker\Calculator;

class Ean {

  /* Public Constants */
  public PATTERN = '/^(?:\d{8}|\d{13})$/';

  /* No Public Properties */

  /* Public Methods */
  public checksum ( string $digits ) : int { }
  public isValid ( string $ean ) : boolean { }

}  
```



## Table of Contents
___
### Constants
___
* [PATTERN](Faker_Calculator_Ean~PATTERN) -  @var string EAN validation pattern *

### Methods
___
* [checksum](Faker_Calculator_Ean~checksum) - Computes the checksum of an EAN number.
* [isValid](Faker_Calculator_Ean~isValid) - Checks whether the provided number is an EAN compliant number and that the checksum is correct.


### Options
___

|Tag|Summary|
|---|---|
|@package|Faker\Calculator|



___

[Go back to Table of Contents](Home)