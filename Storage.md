If the [Repository](https://github.com/williamespindola/field/wiki/Repository) is not enough for you, you can work with storage make other things as you need with native method of [Doctrine](https://github.com/williamespindola/field/wiki/Storage#doctrine) or [Relational](https://github.com/williamespindola/field/wiki/Storage#relational) ORM.

## Doctrine 
```php
use Doctrine\ORM\Tools\Setup;
use WilliamEspindola\Field\Storage\ORM\Doctrine;

$conn            = ['driver' => '', 'user' => '', 'dbname' =>  '', 'password' => ''];
$configXml       = __DIR__ . "vendor/williamespindola/field/config/xml";
$setUp           = Setup::createXMLMetadataConfiguration([$configXml], true);
$storage         = new Doctrine($yourConnection, $setUp);
```

### Repository
```php
$storage->setRepository('WilliamEspindola\Field\Entity\Field');
$repository = $this->getRepository();

// Then you can work with native method os Doctrine
$repository->find($id);
```
### EntityManager
The `getMapper` method give you the [EntityManager](http://www.doctrine-project.org/api/orm/2.0/class-Doctrine.ORM.EntityManager.html) central access point to ORM functionality
```php
$entityManager = $storage->getMapper();

// example native find doctrine method
$field = $entityManager->find('WilliamEspindola\Field\Entity\Field', $id);
// example native query doctrine method
$query = $entityManager->createQuery('SELECT f FROM WilliamEspindola\Field\Entity\Field f WHERE f.id > 10');
$fields = $query->getResult();
```

## Relational

```php
use Respect\Relational\Mapper;
use WilliamEspindola\Field\Storage\ORM\RespectRelational;

$mapper          = new Mapper(new PDO(/* string connection */));
$storage         = new RespectRelational($mapper);
```

Mepper work with fluid interface, so if you are using it you just need it and work like this:

```php
$fields = $mapper->field[$id]->fetch();
$allFields = $mapper->field->fetchAll();
```

### Repository
But if you want the repository of field directly you can work like this

```php
$storage->setRepository('WilliamEspindola\Field\Entity\Field');
$repository = $this->getRepository();

// Then you can work with native method of Relational
$repository[$id]->find($id);
// the same example using concret instead fluid 
$repository->setCondition(['id' => $id]);
$repository->find($id);
```