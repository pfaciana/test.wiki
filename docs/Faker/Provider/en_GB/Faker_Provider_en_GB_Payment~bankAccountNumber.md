
# \Faker\Provider\en_GB\Payment::bankAccountNumber
___
International Bank Account Number (IBAN)

### Description
___

```php
public bankAccountNumber ( string $prefix = '', string $countryCode = 'GB', integer $length = NULL ) : string
```

### Parameters
___
#### prefix
> **Optional.** *(string)* for generating bank account number of a specific bank  **Default: ''**
#### countryCode
> **Optional.** *(string)* ISO 3166-1 alpha-2 country code  **Default: 'GB'**
#### length
> **Required.** *(integer)* total length without country code and 2 check digits

### Returns
___
*(string)*

### See Also
___
* [http://en.wikipedia.org/wiki/International_Bank_Account_Number](http://en.wikipedia.org/wiki/International_Bank_Account_Number)



___

[Go back to \Faker\Provider\en_GB\Payment](Faker_Provider_en_GB_Payment)