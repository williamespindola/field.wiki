## Twig

### Instalation

```php
use WilliamEspindola\Field\Repository\FieldRepository;
use WilliamEspindola\Field\Repository\OptionRepository;

$storage            = 
$twig               = new Twig_Environment($loader);
$fieldRepository    = new FieldRepository($storage);
$optionRepository   = new OptionRepository($storage);
$fieldTwigExtension = new FieldTwigExtension($fieldRepository, $optionRepository)
$twig->addExtension($fieldTwigExtension);
```

### Methods

#### Field Values
Return the field value
```html
{{ fieldValue('field-name') }}
```