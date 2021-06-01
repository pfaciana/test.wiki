
# \Faker\ORM\Propel2\Populator
___
Service class for populating a database using the Propel ORM. A Populator can populate several tables using ActiveRecord classes.


## Synopsis
___

```php
namespace Faker\ORM\Propel2;

class Populator {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public __construct ( \Faker\Generator $generator ) { }
  public addEntity ( mixed $entity, int $number, $customColumnFormatters = [], $customModifiers = [] ) { }
  public execute ( PropelPDO $con = NULL ) : array { }

}  
```



## Table of Contents
___
### Methods
___
* [__construct](Faker_ORM_Propel2_Populator~__construct)
* [addEntity](Faker_ORM_Propel2_Populator~addEntity) - Add an order for the generation of $number records for $entity.
* [execute](Faker_ORM_Propel2_Populator~execute) - Populate the database using all the Entity classes previously added.



___

[Go back to Table of Contents](Home)