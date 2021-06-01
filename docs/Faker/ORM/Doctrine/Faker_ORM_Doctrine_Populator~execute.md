
# \Faker\ORM\Doctrine\Populator::execute
___
Populate the database using all the Entity classes previously added.

### Description
___

```php
public execute ( null|EntityManager $entityManager = NULL ) : array
```

Please note that large amounts of data will result in more memory usage since the the Populator will return all newly created primary keys after executing.

### Parameters
___
#### entityManager
> **Required.** *(null|EntityManager)* A Doctrine connection object

### Returns
___
*(array)* A list of the inserted PKs


___

[Go back to \Faker\ORM\Doctrine\Populator](Faker_ORM_Doctrine_Populator)