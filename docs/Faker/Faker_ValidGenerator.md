
# \Faker\ValidGenerator
___
Proxy for other generators, to return only valid values. Works with Faker\Generator\Base->valid()


## Synopsis
___

```php
namespace Faker;

class ValidGenerator {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public __call ( string $name, array $arguments ) : mixed { }
  public __construct ( Generator $generator, callable|null $validator = NULL, integer $maxRetries = 10000 ) { }
  public __get ( string $attribute ) : mixed { }

}  
```



## Table of Contents
___
### Methods
___
* [__call](Faker_ValidGenerator~__call) - Catch and proxy all generator calls with arguments but return only valid values
* [__construct](Faker_ValidGenerator~__construct)
* [__get](Faker_ValidGenerator~__get) - Catch and proxy all generator calls but return only valid values



___

[Go back to Table of Contents](Home)