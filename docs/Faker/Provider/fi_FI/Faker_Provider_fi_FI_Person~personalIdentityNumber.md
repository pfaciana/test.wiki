
# \Faker\Provider\fi_FI\Person::personalIdentityNumber
___
National Personal Identity Number (Henkilötunnus)

### Description
___

```php
public personalIdentityNumber ( \DateTime $birthdate = NULL, string $gender = NULL ) : string
```

### Parameters
___
#### birthdate
> **Required.** *(\DateTime)*
#### gender
> **Required.** *(string)* Person::GENDER_MALE || Person::GENDER_FEMALE

### Returns
___
*(string)* on format DDMMYYCZZZQ, where DDMMYY is the date of birth, C the century sign, ZZZ the individual number and Q the control character (checksum)

### See Also
___
* [http://www.finlex.fi/fi/laki/ajantasa/2010/20100128](http://www.finlex.fi/fi/laki/ajantasa/2010/20100128)



___

[Go back to \Faker\Provider\fi_FI\Person](Faker_Provider_fi_FI_Person)