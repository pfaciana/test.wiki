
# \Faker\Provider\Payment
___



## Synopsis
___

```php
namespace Faker\Provider;

class Payment extends Base {

  /* No Public Constants */

  /* Public Properties */
  public $expirationDateFormat = 'm/y';

  /* Public Methods */
  public creditCardDetails ( boolean $valid = TRUE ) : array { }
  public creditCardExpirationDate ( boolean $valid = TRUE ) : \DateTime { }
  public creditCardExpirationDateString ( boolean $valid = TRUE, string $expirationDateFormat = NULL ) : string { }
  public creditCardNumber ( string $type = NULL, boolean $formatted = FALSE, string $separator = '-' ) : string { }
  public creditCardType (  ) : string { }
  public iban ( string $countryCode = NULL, string $prefix = '', integer $length = NULL ) : string { }
  public swiftBicNumber (  ) : string { }

}  
```



## Table of Contents
___
### Properties
___
* [expirationDateFormat](Faker_Provider_Payment~$expirationDateFormat)

### Methods
___
* [creditCardDetails](Faker_Provider_Payment~creditCardDetails)
* [creditCardExpirationDate](Faker_Provider_Payment~creditCardExpirationDate)
* [creditCardExpirationDateString](Faker_Provider_Payment~creditCardExpirationDateString)
* [creditCardNumber](Faker_Provider_Payment~creditCardNumber) - Returns the String of a credit card number.
* [creditCardType](Faker_Provider_Payment~creditCardType)
* [iban](Faker_Provider_Payment~iban) - International Bank Account Number (IBAN)
* [swiftBicNumber](Faker_Provider_Payment~swiftBicNumber) - Return the String of a SWIFT/BIC number



___

[Go back to Table of Contents](Home)