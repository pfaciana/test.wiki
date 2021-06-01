
# \Faker\Provider\Payment::creditCardNumber
___
Returns the String of a credit card number.

### Description
___

```php
public creditCardNumber ( string $type = NULL, boolean $formatted = FALSE, string $separator = '-' ) : string
```

### Parameters
___
#### type
> **Required.** *(string)* Supporting any of 'Visa', 'MasterCard', 'American Express', and 'Discover'
#### formatted
> **Optional.** *(boolean)* Set to true if the output string should contain one separator every 4 digits  **Default: FALSE**
#### separator
> **Optional.** *(string)* Separator string for formatting card number.  **Default: 'dash (-)'**

### Returns
___
*(string)*

### Examples
___
#### Example #1
```php
'4485480221084675'
```



___

[Go back to \Faker\Provider\Payment](Faker_Provider_Payment)