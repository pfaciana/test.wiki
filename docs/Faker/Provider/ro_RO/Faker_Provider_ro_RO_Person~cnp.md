
# \Faker\Provider\ro_RO\Person::cnp
___
Personal Numerical Code (CNP)

### Description
___

```php
public cnp ( null|string $gender = NULL, null|string $dateOfBirth = NULL, null|string $county = NULL, null|bool $isResident = TRUE ) : string
```

### Parameters
___
#### gender
> **Required.** *(null|string)* Person::GENDER_MALE or Person::GENDER_FEMALE
#### dateOfBirth
> **Required.** *(null|string)* (1800-2099) 'Y-m-d', 'Y-m', 'Y'  I.E. '1981-06-16', '2085-03', '1900'
#### county
> **Required.** *(null|string)* county code where the CNP was issued
#### isResident
> **Optional.** *(null|bool)* flag if the person resides in Romania  **Default: TRUE**

### Returns
___
*(string)* 13 digits CNP code

### Examples
___
#### Example #1
```php
1111111111118
```


### See Also
___
* [http://ro.wikipedia.org/wiki/Cod_numeric_personal](http://ro.wikipedia.org/wiki/Cod_numeric_personal)



___

[Go back to \Faker\Provider\ro_RO\Person](Faker_Provider_ro_RO_Person)