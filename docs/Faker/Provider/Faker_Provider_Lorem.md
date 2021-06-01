
# \Faker\Provider\Lorem
___



## Synopsis
___

```php
namespace Faker\Provider;

class Lorem extends Base {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public paragraph ( integer $nbSentences = 3, boolean $variableNbSentences = TRUE ) : string { }
  public paragraphs ( integer $nb = 3, bool $asText = FALSE ) : array|string { }
  public sentence ( integer $nbWords = 6, boolean $variableNbWords = TRUE ) : string { }
  public sentences ( integer $nb = 3, bool $asText = FALSE ) : array|string { }
  public text ( integer $maxNbChars = 200 ) : string { }
  public word (  ) : string { }
  public words ( integer $nb = 3, bool $asText = FALSE ) : array|string { }

}  
```



## Table of Contents
___
### Methods
___
* [paragraph](Faker_Provider_Lorem~paragraph) - Generate a single paragraph
* [paragraphs](Faker_Provider_Lorem~paragraphs) - Generate an array of paragraphs
* [sentence](Faker_Provider_Lorem~sentence) - Generate a random sentence
* [sentences](Faker_Provider_Lorem~sentences) - Generate an array of sentences
* [text](Faker_Provider_Lorem~text) - Generate a text string. Depending on the $maxNbChars, returns a string made of words, sentences, or paragraphs.
* [word](Faker_Provider_Lorem~word)
* [words](Faker_Provider_Lorem~words) - Generate an array of random words



___

[Go back to Table of Contents](Home)