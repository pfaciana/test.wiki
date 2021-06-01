
# \Faker\ORM\Spot\Populator
___
Service class for populating a database using the Spot ORM.


## Synopsis
___

```php
namespace Faker\ORM\Spot;

class Populator {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public __construct ( \Faker\Generator $generator, Locator|null $locator = NULL ) { }
  public addEntity ( string $entityName, int $number, array $customColumnFormatters = [], array $customModifiers = [], bool $useExistingData = FALSE ) { }
  public execute ( Locator $locator = NULL ) : array { }

}  
```



## Table of Contents
___
### Methods
___
* [__construct](Faker_ORM_Spot_Populator~__construct) - Populator constructor.
* [addEntity](Faker_ORM_Spot_Populator~addEntity) - Add an order for the generation of $number records for $entity.
* [execute](Faker_ORM_Spot_Populator~execute) - Populate the database using all the Entity classes previously added.



___

[Go back to Table of Contents](Home)