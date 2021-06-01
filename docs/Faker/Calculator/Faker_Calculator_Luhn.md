
# \Faker\Calculator\Luhn
___
Utility class for generating and validating Luhn numbers.

### Description
___

Luhn algorithm is used to validate credit card numbers, IMEI numbers, and National Provider Identifier numbers.

## Synopsis
___

```php
namespace Faker\Calculator;

class Luhn {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public computeCheckDigit ( $partialNumber ) : string { }
  public generateLuhnNumber ( string $partialValue ) : string { }
  public isValid ( string $number ) : bool { }

}  
```



## Table of Contents
___
### Methods
___
* [computeCheckDigit](Faker_Calculator_Luhn~computeCheckDigit)
* [generateLuhnNumber](Faker_Calculator_Luhn~generateLuhnNumber) - Generate a Luhn compliant number.
* [isValid](Faker_Calculator_Luhn~isValid) - Checks whether a number (partial number + check digit) is Luhn compliant


### See Also
___
* [http://en.wikipedia.org/wiki/Luhn_algorithm](http://en.wikipedia.org/wiki/Luhn_algorithm)



___

[Go back to Table of Contents](Home)