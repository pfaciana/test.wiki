
# \Faker\Generator
___



## Synopsis
___

```php
namespace Faker;

class Generator {

  /* No Public Constants */

  /* Public Properties */
  public string $address ;
  public string $amPm ;
  public string $bankAccountNumber ;
  public boolean $boolean ;
  public string $buildingNumber ;
  public string $century ;
  public string $chrome ;
  public string $city ;
  public string $citySuffix ;
  public string $colorName ;
  public string $company ;
  public string $companyEmail ;
  public string $companySuffix ;
  public string $country ;
  public string $countryCode ;
  public string $countryISOAlpha3 ;
  public array $creditCardDetails ;
  public \DateTime $creditCardExpirationDate ;
  public string $creditCardExpirationDateString ;
  public string $creditCardNumber ;
  public string $creditCardType ;
  public string $currencyCode ;
  public \DateTime $dateTime ;
  public \DateTime $dateTimeAD ;
  public \DateTime $dateTimeThisCentury ;
  public \DateTime $dateTimeThisDecade ;
  public \DateTime $dateTimeThisMonth ;
  public \DateTime $dateTimeThisYear ;
  public string $dayOfMonth ;
  public string $dayOfWeek ;
  public string $domainName ;
  public string $domainWord ;
  public string $e164PhoneNumber ;
  public string $ean13 ;
  public string $ean8 ;
  public string $email ;
  public string $fileExtension ;
  public string $firefox ;
  public string $firstName ;
  public string $firstNameFemale ;
  public string $firstNameMale ;
  public string $freeEmail ;
  public string $freeEmailDomain ;
  public string $hexColor ;
  public string $internetExplorer ;
  public string $ipv4 ;
  public string $ipv6 ;
  public string $isbn10 ;
  public string $isbn13 ;
  public string $iso8601 ;
  public string $jobTitle ;
  public string $languageCode ;
  public string $lastName ;
  public float $latitude ;
  public string $linuxPlatformToken ;
  public string $linuxProcessor ;
  public string $localIpv4 ;
  public string $locale ;
  public float $longitude ;
  public string $macAddress ;
  public string $macPlatformToken ;
  public string $macProcessor ;
  public string $md5 ;
  public string $mimeType ;
  public string $month ;
  public string $monthName ;
  public string $name ;
  public string $opera ;
  public string $paragraph ;
  public string|array $paragraphs ;
  public string $password ;
  public string $phoneNumber ;
  public string $postcode ;
  public string $randomAscii ;
  public int $randomDigit ;
  public int $randomDigitNot ;
  public int $randomDigitNotNull ;
  public string $randomLetter ;
  public string $rgbColor ;
  public array $rgbColorAsArray ;
  public string $rgbCssColor ;
  public string $safari ;
  public string $safeColorName ;
  public string $safeEmail ;
  public string $safeEmailDomain ;
  public string $safeHexColor ;
  public string $secondaryAddress ;
  public string $sentence ;
  public string|array $sentences ;
  public string $sha1 ;
  public string $sha256 ;
  public string $slug ;
  public string $state ;
  public string $streetAddress ;
  public string $streetName ;
  public string $streetSuffix ;
  public string $swiftBicNumber ;
  public string $text ;
  public string $timezone ;
  public string $title ;
  public string $titleFemale ;
  public string $titleMale ;
  public string $tld ;
  public int $unixTime ;
  public string $url ;
  public string $userAgent ;
  public string $userName ;
  public string $uuid ;
  public string $vat ;
  public string $windowsPlatformToken ;
  public string $word ;
  public string|array $words ;
  public string $year ;

  /* Public Methods */
  public __call ( string $method, array $attributes ) : mixed { }
  public __destruct (  ) { }
  public __get ( string $attribute ) : mixed { }
  public addProvider ( $provider ) { }
  public amPm ( $max = 'now' ) : string { }
  public asciify ( $string = '****' ) : string { }
  public biasedNumberBetween ( $min = 0, $max = 100, $function = 'sqrt' ) : integer { }
  public boolean ( $chanceOfGettingTrue = 50 ) : boolean { }
  public bothify ( $string = '## ??' ) : string { }
  public creditCardNumber ( $type = NULL, $formatted = FALSE, $separator = '-' ) : string { }
  public date ( $format = 'Y-m-d', $max = 'now' ) : string { }
  public dateTime ( $max = 'now', $timezone = NULL ) : \DateTime { }
  public dateTimeAd ( $max = 'now', $timezone = NULL ) : \DateTime { }
  public dateTimeBetween ( $startDate = '-30 years', $endDate = 'now', $timezone = NULL ) : \DateTime { }
  public dateTimeInInterval ( $date = '-30 years', $interval = '+5 days', $timezone = NULL ) : \DateTime { }
  public dateTimeThisCentury ( $max = 'now', $timezone = NULL ) : \DateTime { }
  public dateTimeThisDecade ( $max = 'now', $timezone = NULL ) : \DateTime { }
  public dateTimeThisMonth ( $max = 'now', $timezone = NULL ) : \DateTime { }
  public dateTimeThisYear ( $max = 'now', $timezone = NULL ) : \DateTime { }
  public dayOfMonth ( $max = 'now' ) : string { }
  public dayOfWeek ( $max = 'now' ) : string { }
  public file ( $sourceDirectory = '/tmp', $targetDirectory = '/tmp', $fullPath = TRUE ) : string { }
  public firstName ( string $gender = NULL ) : string { }
  public format ( $formatter, $arguments = [] ) { }
  public getFormatter ( string $formatter ) : Callable { }
  public getProviders (  ) { }
  public iban ( $countryCode = NULL, $prefix = '', $length = NULL ) : string { }
  public image ( $dir = NULL, $width = 640, $height = 480, $category = NULL, $fullPath = TRUE, $randomize = TRUE, $word = NULL ) : string { }
  public imageUrl ( $width = 640, $height = 480, $category = NULL, $randomize = TRUE, $word = NULL, $gray = FALSE ) : string { }
  public iso8601 ( $max = 'now' ) : string { }
  public lexify ( $string = '????' ) : string { }
  public month ( $max = 'now' ) : string { }
  public monthName ( $max = 'now' ) : string { }
  public name ( string $gender = NULL ) : string { }
  public numberBetween ( $min = 0, $max = 2147483647 ) : int { }
  public numerify ( $string = '###' ) : string { }
  public optional ( $weight = 0.5, $default = NULL ) : Generator { }
  public paragraph ( $nbSentences = 3, $variableNbSentences = TRUE ) : string { }
  public paragraphs ( $nb = 3, $asText = FALSE ) : string|array { }
  public parse ( string $string ) : string { }
  public passthrough ( $passthrough ) : mixed { }
  public password ( $minLength = 6, $maxLength = 20 ) : string { }
  public randomElement ( array $array = ['a', 'b', 'c',] ) : mixed { }
  public randomElements ( array $array = ['a', 'b', 'c',], $count = 1, $allowDuplicates = FALSE ) : array { }
  public randomFloat ( $nbMaxDecimals = NULL, $min = 0, $max = NULL ) : float { }
  public randomHtml ( $maxDepth = 4, $maxWidth = 4 ) : string { }
  public randomKey ( array $array = [] ) : int|string|null { }
  public randomNumber ( $nbDigits = NULL, $strict = FALSE ) : int { }
  public realText ( $maxNbChars = 200, $indexSize = 2 ) : string { }
  public regexify ( $regex = '' ) : string { }
  public seed ( $seed = NULL ) { }
  public sentence ( $nbWords = 6, $variableNbWords = TRUE ) : string { }
  public sentences ( $nb = 3, $asText = FALSE ) : string|array { }
  public shuffle ( $arg = '' ) : array|string { }
  public shuffleArray ( array $array = [] ) : array { }
  public shuffleString ( $string = '', $encoding = 'UTF-8' ) : string { }
  public slug ( $nbWords = 6, $variableNbWords = TRUE ) : string { }
  public text ( $maxNbChars = 200 ) : string { }
  public time ( $format = 'H:i:s', $max = 'now' ) : string { }
  public title ( string $gender = NULL ) : string { }
  public toLower ( $string = '' ) : string { }
  public toUpper ( $string = '' ) : string { }
  public unique ( $reset = FALSE, $maxRetries = 10000 ) : Generator { }
  public unixTime ( $max = 'now' ) : int { }
  public valid ( $validator = NULL, $maxRetries = 10000 ) : Generator { }
  public word (  ) : string { }
  public words ( $nb = 3, $asText = FALSE ) : string|array { }
  public year ( $max = 'now' ) : string { }

}  
```



## Table of Contents
___
### Properties
___
* [address](Faker_Generator~$address)
* [amPm](Faker_Generator~$amPm)
* [bankAccountNumber](Faker_Generator~$bankAccountNumber)
* [boolean](Faker_Generator~$boolean)
* [buildingNumber](Faker_Generator~$buildingNumber)
* [century](Faker_Generator~$century)
* [chrome](Faker_Generator~$chrome)
* [city](Faker_Generator~$city)
* [citySuffix](Faker_Generator~$citySuffix)
* [colorName](Faker_Generator~$colorName)
* [company](Faker_Generator~$company)
* [companyEmail](Faker_Generator~$companyEmail)
* [companySuffix](Faker_Generator~$companySuffix)
* [country](Faker_Generator~$country)
* [countryCode](Faker_Generator~$countryCode)
* [countryISOAlpha3](Faker_Generator~$countryISOAlpha3)
* [creditCardDetails](Faker_Generator~$creditCardDetails)
* [creditCardExpirationDate](Faker_Generator~$creditCardExpirationDate)
* [creditCardExpirationDateString](Faker_Generator~$creditCardExpirationDateString)
* [creditCardNumber](Faker_Generator~$creditCardNumber)
* [creditCardType](Faker_Generator~$creditCardType)
* [currencyCode](Faker_Generator~$currencyCode)
* [dateTime](Faker_Generator~$dateTime)
* [dateTimeAD](Faker_Generator~$dateTimeAD)
* [dateTimeThisCentury](Faker_Generator~$dateTimeThisCentury)
* [dateTimeThisDecade](Faker_Generator~$dateTimeThisDecade)
* [dateTimeThisMonth](Faker_Generator~$dateTimeThisMonth)
* [dateTimeThisYear](Faker_Generator~$dateTimeThisYear)
* [dayOfMonth](Faker_Generator~$dayOfMonth)
* [dayOfWeek](Faker_Generator~$dayOfWeek)
* [domainName](Faker_Generator~$domainName)
* [domainWord](Faker_Generator~$domainWord)
* [e164PhoneNumber](Faker_Generator~$e164PhoneNumber)
* [ean13](Faker_Generator~$ean13)
* [ean8](Faker_Generator~$ean8)
* [email](Faker_Generator~$email)
* [fileExtension](Faker_Generator~$fileExtension)
* [firefox](Faker_Generator~$firefox)
* [firstName](Faker_Generator~$firstName)
* [firstNameFemale](Faker_Generator~$firstNameFemale)
* [firstNameMale](Faker_Generator~$firstNameMale)
* [freeEmail](Faker_Generator~$freeEmail)
* [freeEmailDomain](Faker_Generator~$freeEmailDomain)
* [hexColor](Faker_Generator~$hexColor)
* [internetExplorer](Faker_Generator~$internetExplorer)
* [ipv4](Faker_Generator~$ipv4)
* [ipv6](Faker_Generator~$ipv6)
* [isbn10](Faker_Generator~$isbn10)
* [isbn13](Faker_Generator~$isbn13)
* [iso8601](Faker_Generator~$iso8601)
* [jobTitle](Faker_Generator~$jobTitle)
* [languageCode](Faker_Generator~$languageCode)
* [lastName](Faker_Generator~$lastName)
* [latitude](Faker_Generator~$latitude)
* [linuxPlatformToken](Faker_Generator~$linuxPlatformToken)
* [linuxProcessor](Faker_Generator~$linuxProcessor)
* [localIpv4](Faker_Generator~$localIpv4)
* [locale](Faker_Generator~$locale)
* [longitude](Faker_Generator~$longitude)
* [macAddress](Faker_Generator~$macAddress)
* [macPlatformToken](Faker_Generator~$macPlatformToken)
* [macProcessor](Faker_Generator~$macProcessor)
* [md5](Faker_Generator~$md5)
* [mimeType](Faker_Generator~$mimeType)
* [month](Faker_Generator~$month)
* [monthName](Faker_Generator~$monthName)
* [name](Faker_Generator~$name)
* [opera](Faker_Generator~$opera)
* [paragraph](Faker_Generator~$paragraph)
* [paragraphs](Faker_Generator~$paragraphs)
* [password](Faker_Generator~$password)
* [phoneNumber](Faker_Generator~$phoneNumber)
* [postcode](Faker_Generator~$postcode)
* [randomAscii](Faker_Generator~$randomAscii)
* [randomDigit](Faker_Generator~$randomDigit)
* [randomDigitNot](Faker_Generator~$randomDigitNot)
* [randomDigitNotNull](Faker_Generator~$randomDigitNotNull)
* [randomLetter](Faker_Generator~$randomLetter)
* [rgbColor](Faker_Generator~$rgbColor)
* [rgbColorAsArray](Faker_Generator~$rgbColorAsArray)
* [rgbCssColor](Faker_Generator~$rgbCssColor)
* [safari](Faker_Generator~$safari)
* [safeColorName](Faker_Generator~$safeColorName)
* [safeEmail](Faker_Generator~$safeEmail)
* [safeEmailDomain](Faker_Generator~$safeEmailDomain)
* [safeHexColor](Faker_Generator~$safeHexColor)
* [secondaryAddress](Faker_Generator~$secondaryAddress)
* [sentence](Faker_Generator~$sentence)
* [sentences](Faker_Generator~$sentences)
* [sha1](Faker_Generator~$sha1)
* [sha256](Faker_Generator~$sha256)
* [slug](Faker_Generator~$slug)
* [state](Faker_Generator~$state)
* [streetAddress](Faker_Generator~$streetAddress)
* [streetName](Faker_Generator~$streetName)
* [streetSuffix](Faker_Generator~$streetSuffix)
* [swiftBicNumber](Faker_Generator~$swiftBicNumber)
* [text](Faker_Generator~$text)
* [timezone](Faker_Generator~$timezone)
* [title](Faker_Generator~$title)
* [titleFemale](Faker_Generator~$titleFemale)
* [titleMale](Faker_Generator~$titleMale)
* [tld](Faker_Generator~$tld)
* [unixTime](Faker_Generator~$unixTime)
* [url](Faker_Generator~$url)
* [userAgent](Faker_Generator~$userAgent)
* [userName](Faker_Generator~$userName)
* [uuid](Faker_Generator~$uuid)
* [vat](Faker_Generator~$vat)
* [windowsPlatformToken](Faker_Generator~$windowsPlatformToken)
* [word](Faker_Generator~$word)
* [words](Faker_Generator~$words)
* [year](Faker_Generator~$year)

### Methods
___
* [__call](Faker_Generator~__call)
* [__destruct](Faker_Generator~__destruct)
* [__get](Faker_Generator~__get)
* [addProvider](Faker_Generator~addProvider)
* [amPm](Faker_Generator~amPm)
* [asciify](Faker_Generator~asciify)
* [biasedNumberBetween](Faker_Generator~biasedNumberBetween)
* [boolean](Faker_Generator~boolean)
* [bothify](Faker_Generator~bothify)
* [creditCardNumber](Faker_Generator~creditCardNumber)
* [date](Faker_Generator~date)
* [dateTime](Faker_Generator~dateTime)
* [dateTimeAd](Faker_Generator~dateTimeAd)
* [dateTimeBetween](Faker_Generator~dateTimeBetween)
* [dateTimeInInterval](Faker_Generator~dateTimeInInterval)
* [dateTimeThisCentury](Faker_Generator~dateTimeThisCentury)
* [dateTimeThisDecade](Faker_Generator~dateTimeThisDecade)
* [dateTimeThisMonth](Faker_Generator~dateTimeThisMonth)
* [dateTimeThisYear](Faker_Generator~dateTimeThisYear)
* [dayOfMonth](Faker_Generator~dayOfMonth)
* [dayOfWeek](Faker_Generator~dayOfWeek)
* [file](Faker_Generator~file)
* [firstName](Faker_Generator~firstName)
* [format](Faker_Generator~format)
* [getFormatter](Faker_Generator~getFormatter)
* [getProviders](Faker_Generator~getProviders)
* [iban](Faker_Generator~iban)
* [image](Faker_Generator~image)
* [imageUrl](Faker_Generator~imageUrl)
* [iso8601](Faker_Generator~iso8601)
* [lexify](Faker_Generator~lexify)
* [month](Faker_Generator~month)
* [monthName](Faker_Generator~monthName)
* [name](Faker_Generator~name)
* [numberBetween](Faker_Generator~numberBetween)
* [numerify](Faker_Generator~numerify)
* [optional](Faker_Generator~optional)
* [paragraph](Faker_Generator~paragraph)
* [paragraphs](Faker_Generator~paragraphs)
* [parse](Faker_Generator~parse) - Replaces tokens ('{{ tokenName }}') with the result from the token method call
* [passthrough](Faker_Generator~passthrough)
* [password](Faker_Generator~password)
* [randomElement](Faker_Generator~randomElement)
* [randomElements](Faker_Generator~randomElements)
* [randomFloat](Faker_Generator~randomFloat)
* [randomHtml](Faker_Generator~randomHtml)
* [randomKey](Faker_Generator~randomKey)
* [randomNumber](Faker_Generator~randomNumber)
* [realText](Faker_Generator~realText)
* [regexify](Faker_Generator~regexify)
* [seed](Faker_Generator~seed)
* [sentence](Faker_Generator~sentence)
* [sentences](Faker_Generator~sentences)
* [shuffle](Faker_Generator~shuffle)
* [shuffleArray](Faker_Generator~shuffleArray)
* [shuffleString](Faker_Generator~shuffleString)
* [slug](Faker_Generator~slug)
* [text](Faker_Generator~text)
* [time](Faker_Generator~time)
* [title](Faker_Generator~title)
* [toLower](Faker_Generator~toLower)
* [toUpper](Faker_Generator~toUpper)
* [unique](Faker_Generator~unique)
* [unixTime](Faker_Generator~unixTime)
* [valid](Faker_Generator~valid)
* [word](Faker_Generator~word)
* [words](Faker_Generator~words)
* [year](Faker_Generator~year)



___

[Go back to Table of Contents](Home)