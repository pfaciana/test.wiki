
# \Faker\UniqueGenerator
___
Proxy for other generators, to return only unique values. Works with Faker\Generator\Base->unique()


## Synopsis
___

```php
namespace Faker;

class UniqueGenerator {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public __call ( string $name, array $arguments ) : mixed { }
  public __construct ( Generator $generator, integer $maxRetries = 10000 ) { }
  public __get ( string $attribute ) : mixed { }

}  
```



## Table of Contents
___
### Methods
___
* [__call](Faker_UniqueGenerator~__call) - Catch and proxy all generator calls with arguments but return only unique values
* [__construct](Faker_UniqueGenerator~__construct)
* [__get](Faker_UniqueGenerator~__get) - Catch and proxy all generator calls but return only unique values



___

[Go back to Table of Contents](Home)