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

### EntityManager
The `getMapper` method give you the [EntityManager](http://www.doctrine-project.org/api/orm/2.0/class-Doctrine.ORM.EntityManager.html) central access point to ORM functionality
```php
$entityManager = $storage->getMapper();
```

## Relational
```php
use Respect\Relational\Mapper;
use WilliamEspindola\Field\Storage\ORM\RespectRelational;

$mapper          = new Mapper(new PDO(/* string connection */));
$storage         = new RespectRelational($mapper);
```