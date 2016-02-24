The following examples show all valid field types that [[setField()|setField()]] will accept along with the full list of parameters that can accompany them. See [[Field parameters|Field-parameters]] for further details on each parameter.

`type`, `name` and `label` are required for every field. All other parameters are optional except were noted in the code examples below. The `name` parameter determines how the field is referenced by the class. It is also used for the `name` attribute when creating the HTML input. If `id` is set and `name` is not, `name` will be given the same value as `id`.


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
      'value'              => '...'
   ],
]);
```

### Email

```php
$FormData->setFields([
  [
      'type'               => 'email',
      'name'               => '...',   // required if id is not declared
      'label'              => '...',   // required
      'id'                 => '...',   // optional
      'max_length'         => '...',   // optional
      'min_length'         => '...',   // optional
      'placeholder'        => '...',   // optional
      'required'           => '...',   // optional
      'required_message'   => '...',   // optional
      'value'              => '...'    // optional
   ],
]);
```

### Hidden

```php
$FormData->setFields([
   [
      'type'               => 'hidden',
      'name'               => '...',   // required if id is not declared
      'id'                 => '...',   // optional
      'required'           => '...',   // optional
      'required_message'   => '...',   // optional
      'value'              => '...'    // optional
   ],
]);
```

### Number

```php
$FormData->setFields([
   [
      'type'               => 'number',
      'name'               => '...',   // required if id is not declared
      'label'              => '...',   // required
      'id'                 => '...',   // optional
      'max'                => '...',   // optional
      'min'                => '...',   // optional
      'placeholder'        => '...',   // optional
      'required'           => '...',   // optional
      'required_message'   => '...',   // optional
      'step'               => '...',   // optional
      'value'              => '...'    // optional
   ],
]);
```

### Password

```php
$FormData->setFields([
   [
      'type'               => 'password',
      'name'               => '...',   // required if id is not declared
      'label'              => '...',   // required
      'id'                 => '...',   // optional
      'max_length'         => '...',   // optional
      'min_length'         => '...',   // optional
      'placeholder'        => '...',   // optional
      'required'           => '...',   // optional
      'required_message'   => '...',   // optional
      'value'              => '...'    // optional
   ],
]);
```

### Radio

```php
$FormData->setFields([
   [
      'type'               => 'radio',
      'name'               => '...',   // required if id is not declared
      'label'              => '...',   // required
      'option'             => '...',   // optional
      'id'                 => '...',   // optional
      'required'           => '...',   // optional
      'required_message'   => '...',   // optional
      'value'              => '...'    // optional
   ],
]);
```

### Select

```php
$FormData->setFields([
   [
      'type'               => 'select',
      'name'               => '...',   // required if id is not declared
      'label'              => '...',   // required
      'option'             => '...',   // required
      'id'                 => '...',   // optional
      'max'                => '...',   // optional
      'min'                => '...',   // optional
      'multiple'           => '...',   // optional
      'placeholder'        => '...',   // optional
      'required'           => '...',   // optional
      'required_message'   => '...',   // optional
      'value'              => '...'    // optional
   ],
]);
```

### Text

```php
$FormData->setFields([
   [
      'type'               => 'text',
      'name'               => '...',   // required if id is not declared
      'label'              => '...',   // required
      'id'                 => '...',   // optional
      'max_length'         => '...',   // optional
      'min_length'         => '...',   // optional
      'placeholder'        => '...',   // optional
      'required'           => '...',   // optional
      'required_message'   => '...',   // optional
      'value'              => '...'    // optional
   ],
]);
```

### Textarea

```php
$FormData->setFields([
   [
      'type'               => 'teaxtarea',
      'name'               => '...',   // required if id is not declared
      'label'              => '...',   // required
      'id'                 => '...',   // optional
      'max_length'         => '...',   // optional
      'max_nl'             => '...',   // optional
      'min_length'         => '...',   // optional
      'placeholder'        => '...',   // optional
      'required'           => '...',   // optional
      'required_message'   => '...',   // optional
      'value'              => '...'    // optional
   ]
]);
```
