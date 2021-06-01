
# \Faker\Calculator\Iban
___



## Synopsis
___

```php
namespace Faker\Calculator;

class Iban {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public alphaToNumber ( string $char ) : int { }
  public checksum ( string $iban ) : string { }
  public isValid ( string $iban ) : boolean { }
  public mod97 ( string $number ) : int { }

}  
```



## Table of Contents
___
### Methods
___
* [alphaToNumber](Faker_Calculator_Iban~alphaToNumber) - Converts letter to number
* [checksum](Faker_Calculator_Iban~checksum) - Generates IBAN Checksum
* [isValid](Faker_Calculator_Iban~isValid) - Checks whether an IBAN has a valid checksum
* [mod97](Faker_Calculator_Iban~mod97) - Calculates mod97 on a numeric string



___

[Go back to Table of Contents](Home)