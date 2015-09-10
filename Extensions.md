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
```html
@param string Name of Field  
@return string Value of field
{{ fieldValue('field-name') }}
```

#### Field
```html
@param string $name Name of field  
@return array Field [Object](https://github.com/williamespindola/field/wiki/Extensions#field-object)
{{ field('field-name') }}
```

#### Field Options
```html
@param $name Name of Field
@return array Field [Object](https://github.com/williamespindola/field/wiki/Extensions#field-object) with your options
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