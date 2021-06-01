
# \Faker\Provider\Base
___



## Synopsis
___

```php
namespace Faker\Provider;

class Base {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public __construct ( \Faker\Generator $generator ) { }
  public asciify ( string $string = '****' ) : string { }
  public bothify ( string $string = '## ??' ) : string { }
  public lexify ( string $string = '????' ) : string { }
  public numberBetween ( integer $int1 = 0, integer $int2 = 2147483647 ) : integer { }
  public numerify ( string $string = '###' ) : string { }
  public optional ( float|integer $weight = 0.5, $default = NULL ) : mixed|null { }
  public passthrough ( mixed $value ) : mixed { }
  public randomAscii (  ) { }
  public randomDigit (  ) : integer { }
  public randomDigitNot ( int $except ) : int { }
  public randomDigitNotNull (  ) : integer { }
  public randomElement ( array $array = ['a', 'b', 'c',] ) : mixed { }
  public randomElements ( array $array = ['a', 'b', 'c',], integer $count = 1, boolean $allowDuplicates = FALSE ) : array { }
  public randomFloat ( int $nbMaxDecimals = NULL, int|float $min = 0, int|float $max = NULL ) : float { }
  public randomKey ( array $array = [] ) : int|string|null { }
  public randomLetter (  ) : string { }
  public randomNumber ( integer $nbDigits = NULL, boolean $strict = FALSE ) : integer { }
  public regexify ( string $regex = '' ) : string { }
  public shuffle ( array|string $arg = '' ) : array|string { }
  public shuffleArray ( array $array = [] ) : array { }
  public shuffleString ( string $string = '', string $encoding = 'UTF-8' ) : string { }
  public toLower ( string $string = '' ) : string { }
  public toUpper ( string $string = '' ) : string { }
  public unique ( boolean $reset = FALSE, integer $maxRetries = 10000 ) : UniqueGenerator { }
  public valid ( Closure $validator = NULL, integer $maxRetries = 10000 ) : ValidGenerator { }

}  
```



## Table of Contents
___
### Methods
___
* [__construct](Faker_Provider_Base~__construct)
* [asciify](Faker_Provider_Base~asciify) - Replaces * signs with random numbers and letters and special characters
* [bothify](Faker_Provider_Base~bothify) - Replaces hash signs ('#') and question marks ('?') with random numbers and letters An asterisk ('*') is replaced with either a random number or a random letter
* [lexify](Faker_Provider_Base~lexify) - Replaces all question mark ('?') occurrences with a random letter
* [numberBetween](Faker_Provider_Base~numberBetween) - Returns a random number between $int1 and $int2 (any order)
* [numerify](Faker_Provider_Base~numerify) - Replaces all hash sign ('#') occurrences with a random number Replaces all percentage sign ('%') occurrences with a not null number
* [optional](Faker_Provider_Base~optional) - Chainable method for making any formatter optional.
* [passthrough](Faker_Provider_Base~passthrough) - Returns the passed value
* [randomAscii](Faker_Provider_Base~randomAscii) - Returns a random ASCII character (excluding accents and special chars)
* [randomDigit](Faker_Provider_Base~randomDigit) - Returns a random number between 0 and 9
* [randomDigitNot](Faker_Provider_Base~randomDigitNot) - Generates a random digit, which cannot be $except
* [randomDigitNotNull](Faker_Provider_Base~randomDigitNotNull) - Returns a random number between 1 and 9
* [randomElement](Faker_Provider_Base~randomElement) - Returns a random element from a passed array
* [randomElements](Faker_Provider_Base~randomElements) - Returns randomly ordered subsequence of $count elements from a provided array
* [randomFloat](Faker_Provider_Base~randomFloat) - Return a random float number
* [randomKey](Faker_Provider_Base~randomKey) - Returns a random key from a passed associative array
* [randomLetter](Faker_Provider_Base~randomLetter) - Returns a random letter from a to z
* [randomNumber](Faker_Provider_Base~randomNumber) - Returns a random integer with 0 to $nbDigits digits.
* [regexify](Faker_Provider_Base~regexify) - Transforms a basic regular expression into a random string satisfying the expression.
* [shuffle](Faker_Provider_Base~shuffle) - Returns a shuffled version of the argument.
* [shuffleArray](Faker_Provider_Base~shuffleArray) - Returns a shuffled version of the array.
* [shuffleString](Faker_Provider_Base~shuffleString) - Returns a shuffled version of the string.
* [toLower](Faker_Provider_Base~toLower) - Converts string to lowercase. Uses mb_string extension if available.
* [toUpper](Faker_Provider_Base~toUpper) - Converts string to uppercase. Uses mb_string extension if available.
* [unique](Faker_Provider_Base~unique) - Chainable method for making any formatter unique.
* [valid](Faker_Provider_Base~valid) - Chainable method for forcing any formatter to return only valid values.



___

[Go back to Table of Contents](Home)