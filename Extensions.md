## Twig

### Instalation

```php
use WilliamEspindola\Field\Repository\FieldRepository;
use WilliamEspindola\Field\Repository\OptionRepository;

$twig               = new Twig_Environment($loader);
$fieldRepository    = new FieldRepository($storage); // see about repositories on https://github.com/williamespindola/field/wiki/Repository 
$optionRepository   = new OptionRepository($storage); // see about repositories on https://github.com/williamespindola/field/wiki/Repository 
$fieldTwigExtension = new FieldTwigExtension($fieldRepository, $optionRepository)

$twig->addExtension($fieldTwigExtension);
```

### Methods

#### Field Values
Return the field value
```html
{{ fieldValue('field-name') }}
```

#### Field
param string $name Name of field  
return array Field Object
```html
{{ field('field-name') }}
```

#### Field Options
Return the field array ['id' => '', 'name' => '', 'type' => '', 'value' => '', 'label' => '']
```html
{{ optionsOfField('field-name') }}
```

##### Field object 
```php
    /**
     * @var integer
     */
    public $id;

    /**
     * @var string
     */
    private $name;

    /**
     * @var string
     */
    private $type;

    /**
     * @var text
     */
    private $value;

    /**
     * @var string
     */
    private $label;
```