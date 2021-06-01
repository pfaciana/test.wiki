
# \Faker\Provider\nl_BE\Person::rrn
___
Belgian Rijksregister numbers are used to identify each citizen, it consists of three parts, the person's day of birth, in the format 'ymd', followed by a number between 1 and 997, odd for males, even for females. The last part is used to check if it's a valid number.

### Description
___

```php
public rrn ( string|null $gender = NULL ) : string
```

### Parameters
___
#### gender
> **Required.** *(string|null)* 'male', 'female' or null for any

### Returns
___
*(string)*

### See Also
___
* [https://nl.wikipedia.org/wiki/Rijksregisternummer](https://nl.wikipedia.org/wiki/Rijksregisternummer)



___

[Go back to \Faker\Provider\nl_BE\Person](Faker_Provider_nl_BE_Person)