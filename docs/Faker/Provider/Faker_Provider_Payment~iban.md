
# \Faker\Provider\Payment::iban
___
International Bank Account Number (IBAN)

### Description
___

```php
public iban ( string $countryCode = NULL, string $prefix = '', integer $length = NULL ) : string
```

### Parameters
___
#### countryCode
> **Required.** *(string)* ISO 3166-1 alpha-2 country code
#### prefix
> **Optional.** *(string)* for generating bank account number of a specific bank  **Default: ''**
#### length
> **Required.** *(integer)* total length without country code and 2 check digits

### Returns
___
*(string)*

### See Also
___
* [http://en.wikipedia.org/wiki/International_Bank_Account_Number](http://en.wikipedia.org/wiki/International_Bank_Account_Number)



___

[Go back to \Faker\Provider\Payment](Faker_Provider_Payment)