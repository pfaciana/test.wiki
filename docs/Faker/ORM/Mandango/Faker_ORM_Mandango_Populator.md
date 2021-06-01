
# \Faker\ORM\Mandango\Populator
___
Service class for populating a database using Mandango. A Populator can populate several tables using ActiveRecord classes.


## Synopsis
___

```php
namespace Faker\ORM\Mandango;

class Populator {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public __construct ( \Faker\Generator $generator, Mandango $mandango ) { }
  public addEntity ( mixed $entity, int $number, $customColumnFormatters = [] ) { }
  public execute (  ) : array { }

}  
```



## Table of Contents
___
### Methods
___
* [__construct](Faker_ORM_Mandango_Populator~__construct)
* [addEntity](Faker_ORM_Mandango_Populator~addEntity) - Add an order for the generation of $number records for $entity.
* [execute](Faker_ORM_Mandango_Populator~execute) - Populate the database using all the Entity classes previously added.



___

[Go back to Table of Contents](Home)