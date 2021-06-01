
# \Faker\Provider\kk_KZ\Person
___



## Synopsis
___

```php
namespace Faker\Provider\kk_KZ;

class Person extends \Faker\Provider\Person {

  /* Public Constants */
  public CENTURY_19TH = 0;
  public CENTURY_20TH = 1;
  public CENTURY_21ST = 2;
  public FEMALE_CENTURY_19TH = 2;
  public FEMALE_CENTURY_20TH = 4;
  public FEMALE_CENTURY_21ST = 6;
  public GENDER_FEMALE = 1;
  public GENDER_MALE = 0;
  public MALE_CENTURY_19TH = 1;
  public MALE_CENTURY_20TH = 3;
  public MALE_CENTURY_21ST = 5;

  /* Public Properties */
  public array $firstSequenceBitWeights = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11,];
  public array $genderCenturyMap = ['[object Object]' => ['[object Object]' => '[object Object]::FEMALE_CENTURY_21ST',],];
  public array $secondSequenceBitWeights = [3, 4, 5, 6, 7, 8, 9, 10, 11, 1, 2,];

  /* Public Methods */
  public checkSum ( string $iinValue ) : integer { }
  public individualIdentificationNumber ( \DateTime $birthDate = NULL, integer $gender = '[object Object]::GENDER_MALE' ) : string { }

}  
```



## Table of Contents
___
### Constants
___
* [CENTURY_19TH](Faker_Provider_kk_KZ_Person~CENTURY_19TH)
* [CENTURY_20TH](Faker_Provider_kk_KZ_Person~CENTURY_20TH)
* [CENTURY_21ST](Faker_Provider_kk_KZ_Person~CENTURY_21ST)
* [FEMALE_CENTURY_19TH](Faker_Provider_kk_KZ_Person~FEMALE_CENTURY_19TH)
* [FEMALE_CENTURY_20TH](Faker_Provider_kk_KZ_Person~FEMALE_CENTURY_20TH)
* [FEMALE_CENTURY_21ST](Faker_Provider_kk_KZ_Person~FEMALE_CENTURY_21ST)
* [GENDER_FEMALE](Faker_Provider_kk_KZ_Person~GENDER_FEMALE)
* [GENDER_MALE](Faker_Provider_kk_KZ_Person~GENDER_MALE)
* [MALE_CENTURY_19TH](Faker_Provider_kk_KZ_Person~MALE_CENTURY_19TH)
* [MALE_CENTURY_20TH](Faker_Provider_kk_KZ_Person~MALE_CENTURY_20TH)
* [MALE_CENTURY_21ST](Faker_Provider_kk_KZ_Person~MALE_CENTURY_21ST)

### Properties
___
* [firstSequenceBitWeights](Faker_Provider_kk_KZ_Person~$firstSequenceBitWeights)
* [genderCenturyMap](Faker_Provider_kk_KZ_Person~$genderCenturyMap)
* [secondSequenceBitWeights](Faker_Provider_kk_KZ_Person~$secondSequenceBitWeights)

### Methods
___
* [checkSum](Faker_Provider_kk_KZ_Person~checkSum)
* [individualIdentificationNumber](Faker_Provider_kk_KZ_Person~individualIdentificationNumber) - National Individual Identification Numbers



___

[Go back to Table of Contents](Home)