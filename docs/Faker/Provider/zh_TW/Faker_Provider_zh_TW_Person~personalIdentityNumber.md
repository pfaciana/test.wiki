
# \Faker\Provider\zh_TW\Person::personalIdentityNumber
___


### Description
___

```php
public personalIdentityNumber ( string $gender = NULL ) : string
```

### Parameters
___
#### gender
> **Required.** *(string)* Person::GENDER_MALE || Person::GENDER_FEMALE

### Returns
___
*(string)* Length 10 alphanumeric characters, begins with 1 latin character (birthplace), 1 number (gender) and then 8 numbers (the last one is check digit).

### See Also
___
* [https://en.wikipedia.org/wiki/National_Identification_Card_(Republic_of_China)](https://en.wikipedia.org/wiki/National_Identification_Card_(Republic_of_China))



___

[Go back to \Faker\Provider\zh_TW\Person](Faker_Provider_zh_TW_Person)