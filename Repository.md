This documentation still in development

Today we use [Respect\Relational](http://respect.li/Relational) as ORM, put we can suporte others like Doctrine or Propel

### instance
```php
use WilliamEspindola\Field\Storage\ORM\RespectRelational;
use WilliamEspindola\Field\Repository\FieldRepository;

$relational = new RespectRelational(/* mapper instance for the time */);
$repository = new FieldRepository($relational);

```

### Saving
```php
use WilliamEspindola\Field\Entity\Field;

$field = new Field();

$field->setName('field-name');
$field->setType('text');
$field->setLabel('Field Name');

$repository-save($field);
```php
