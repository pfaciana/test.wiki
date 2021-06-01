
# \Faker\Provider\pt_BR\PhoneNumber
___



## Synopsis
___

```php
namespace Faker\Provider\pt_BR;

class PhoneNumber extends \Faker\Provider\PhoneNumber {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public areaCode (  ) : string { }
  public cellphone ( bool $formatted = TRUE ) : string { }
  public cellphoneNumber ( bool $formatted = TRUE ) : string { }
  public landline ( bool $formatted = TRUE ) : string { }
  public landlineNumber ( bool $formatted = TRUE ) : string { }
  public phone ( bool $formatted = TRUE ) : mixed { }
  public phoneNumber (  ) : mixed { }
  public phoneNumberCleared (  ) : mixed { }

}  
```



## Table of Contents
___
### Methods
___
* [areaCode](Faker_Provider_pt_BR_PhoneNumber~areaCode) - Generates a 2-digit area code not composed by zeroes.
* [cellphone](Faker_Provider_pt_BR_PhoneNumber~cellphone) - Generates a 9-digit cellphone number without formatting characters.
* [cellphoneNumber](Faker_Provider_pt_BR_PhoneNumber~cellphoneNumber) - Concatenates {@link areaCode} and {@link cellphone} into a national cellphone number.
* [landline](Faker_Provider_pt_BR_PhoneNumber~landline) - Generates an 9-digit landline number without formatting characters.
* [landlineNumber](Faker_Provider_pt_BR_PhoneNumber~landlineNumber) - Concatenates {@link areaCode} and {@link landline} into a national landline number.
* [phone](Faker_Provider_pt_BR_PhoneNumber~phone) - Randomizes between cellphone and landline numbers.
* [phoneNumber](Faker_Provider_pt_BR_PhoneNumber~phoneNumber) - Randomizes between complete cellphone and landline numbers.
* [phoneNumberCleared](Faker_Provider_pt_BR_PhoneNumber~phoneNumberCleared) - Randomizes between complete cellphone and landline numbers, cleared from formatting symbols.



___

[Go back to Table of Contents](Home)