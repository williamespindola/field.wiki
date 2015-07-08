This documentation still in development. Must be inproved and revised!

Today we use [Respect\Relational](http://respect.li/Relational) as ORM, put we can suporte others like Doctrine or Propel

### Instance
```php
use WilliamEspindola\Field\Storage\ORM\RespectRelational;
use WilliamEspindola\Field\Repository\FieldRepository;

$relational = new RespectRelational(/* mapper instance for the time */);
$repository = new FieldRepository($relational);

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
$repository->findOne(['id' => 1]);
```
#### Find by
```php
$repository->findBy(['name LIKE' => 'William']);
```
