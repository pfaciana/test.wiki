
# \Faker\ORM\Doctrine\Populator
___
Service class for populating a database using the Doctrine ORM or ODM. A Populator can populate several tables using ActiveRecord classes.


## Synopsis
___

```php
namespace Faker\ORM\Doctrine;

class Populator {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public __construct ( Generator $generator, ObjectManager|null $manager = NULL, int $batchSize = 1000 ) { }
  public addEntity ( mixed $entity, int $number, $customColumnFormatters = [], $customModifiers = [], $generateId = FALSE ) { }
  public execute ( null|EntityManager $entityManager = NULL ) : array { }

}  
```



## Table of Contents
___
### Methods
___
* [__construct](Faker_ORM_Doctrine_Populator~__construct) - Populator constructor.
* [addEntity](Faker_ORM_Doctrine_Populator~addEntity) - Add an order for the generation of $number records for $entity.
* [execute](Faker_ORM_Doctrine_Populator~execute) - Populate the database using all the Entity classes previously added.



___

[Go back to Table of Contents](Home)