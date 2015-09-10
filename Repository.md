Today you can use [respect\relational](http://respect.li/Relational) or [doctrine/orm](http://docs.doctrine-project.org/projects/doctrine-orm/en/latest/index.html) as ORM. Just add on your composer.json the ORM that work for you.
See the [composer.json](https://github.com/williamespindola/field/blob/master/composer.json#L29-L32) file to check the compatible versions

[Work with doctrine](https://github.com/williamespindola/field/wiki/Repository#Work with doctrine)  
[Work with relational](https://github.com/williamespindola/field/wiki/Repository#Work with relational)    

### Instance
```php
use WilliamEspindola\Field\Storage\ORM\RespectRelational; // for relational
use WilliamEspindola\Field\Storage\ORM\Doctrine; // for doctrine

// Available repositories; 
use WilliamEspindola\Field\Repository\FieldRepository;
use WilliamEspindola\Field\Repository\CollectionRepository;
use WilliamEspindola\Field\Repository\CollectionFieldRepository;
use WilliamEspindola\Field\Repository\OptionRepository;

$storage = new RespectRelational(/* mapper instance */); // or Doctrine(connection, setup);
$repository = new FieldRepository($storage);

```
### Saving
To create or update 
```php
use WilliamEspindola\Field\Entity\Field;

$field = new Field();

$field->setName('field-name');
$field->setType('text');
$field->setLabel('Field Name');

$repository-save($field);
```
### Finding
The criteria use Respect\Relational Convention in this case
#### Find one
```php
$repository->find(1); // by id
```
#### Find by
```php
$repository->findBy(['name' => 'fieldname']);
```