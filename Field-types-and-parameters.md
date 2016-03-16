The following examples show all valid field types that [[setField()|setField()]] and [[setFields()|setFields()]] will accept, along with the full list of parameters that can accompany them. See [[Field parameters|Field-parameters]] for further details on each parameter.

`type`, `name` and `label` are required for every field. All other parameters are optional except where noted in the code examples below. The `name` parameter determines how the field is referenced by the class. It is also used for the `name` attribute when creating the HTML input. If `id` is set and `name` is not, `name` will be given the same value as `id`.


### checkbox

```php
$FormData->setFields([
   [
      'type'               => 'checkbox',
      'name'               => '...',
      'label'              => '...',
      'checkbox_value'     => '...',
      'checkbox_value_alt' => '...',
      'id'                 => '...',
      'required'           => '...',
      'required_message'   => '...',
      'value'              => '...',
   ],
]);
```

### Email

```php
$FormData->setFields([
   [
      'type'               => 'email',
      'name'               => '...',
      'label'              => '...',
      'id'                 => '...',
      'max_length'         => '...',
      'min_length'         => '...',
      'placeholder'        => '...',
      'required'           => '...',
      'required_message'   => '...',
      'value'              => '...',
   ],
]);
```

### Hidden

```php
$FormData->setFields([
   [
      'type'               => 'hidden',
      'name'               => '...',
      'id'                 => '...',
      'required'           => '...',
      'required_message'   => '...',
      'value'              => '...',
   ],
]);
```

### Number

```php
$FormData->setFields([
   [
      'type'               => 'number',
      'name'               => '...',
      'label'              => '...',
      'id'                 => '...',
      'max'                => '...',
      'min'                => '...',
      'placeholder'        => '...',
      'required'           => '...',
      'required_message'   => '...',
      'step'               => '...',
      'value'              => '...',
   ],
]);
```

### Password

```php
$FormData->setFields([
   [
      'type'               => 'password',
      'name'               => '...',
      'label'              => '...',
      'id'                 => '...',
      'max_length'         => '...',
      'min_length'         => '...',
      'placeholder'        => '...',
      'required'           => '...',
      'required_message'   => '...',
      'value'              => '...',
   ],
]);
```

### Radio

```php
$FormData->setFields([
   [
      'type'               => 'radio',
      'name'               => '...',
      'label'              => '...',
      'option'             => '...', // optional
      'id'                 => '...',
      'required'           => '...',
      'required_message'   => '...',
      'value'              => '...',
   ],
]);
```

### Select

```php
$FormData->setFields([
   [
      'type'               => 'select',
      'name'               => '...',
      'label'              => '...',
      'option'             => [], // required
      'id'                 => '...',
      'max'                => '...',
      'min'                => '...',
      'multiple'           => '...',
      'placeholder'        => '...',
      'required'           => '...',
      'required_message'   => '...',
      'value'              => '...',
   ],
]);
```

### Text

```php
$FormData->setFields([
   [
      'type'               => 'text',
      'name'               => '...',
      'label'              => '...',
      'id'                 => '...',
      'max_length'         => '...',
      'min_length'         => '...',
      'placeholder'        => '...',
      'required'           => '...',
      'required_message'   => '...',
      'value'              => '...',
   ],
]);
```

### Textarea

```php
$FormData->setFields([
   [
      'type'               => 'teaxtarea',
      'name'               => '...',
      'label'              => '...',
      'id'                 => '...',
      'max_length'         => '...',
      'max_nl'             => '...',
      'min_length'         => '...',
      'placeholder'        => '...',
      'required'           => '...',
      'required_message'   => '...',
      'value'              => '...',
   ],
]);
```
