This documentation still in development

Today we use (Respect\Relational)[http://respect.li/Relational] as ORM, put we can suporte others like Doctrine or Propel

The 

To consume the Fields you need to instance `RespectRelational` and `FieldRepository` like this

```php
use WilliamEspindola\Field\Storage\ORM\RespectRelational;
use WilliamEspindola\Field\Repository\FieldRepository;
use WilliamEspindola\Field\Entity\Field;

$relational = new RespectRelational(/* mapper instance for the time */);
$repository = new FieldRepository($relational);
$field = new Field();


$field->setName($input->getArgument('name'));
$field->setType($input->getArgument('type'));
$field->setLabel($input->getArgument('label'));
```
