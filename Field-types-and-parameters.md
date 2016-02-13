The following example shows all valid field types that [[setField()|setField()]] will accept and the required and optional parameters that can accompany them. See [[Field parameters|Field-parameters]] for further details on each parameter.

`name` is required for every field although if omitted, `id` will be used if set.


```php
$FormData->setFields([
   
   // checkbox
   [
      'type'               => 'checkbox',
      'name'               => '...',   // required if id is not declared
      'label'              => '...',   // required
      'checkbox_value'     => '...',   // optional
      'checkbox_value_alt' => '...',   // optional
      'id'                 => '...',   // optional
      'required'           => '...',   // optional
      'required_message'   => '...',   // optional
      'value'              => '...'    // optional
   ],
   
   // email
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
   
   // hidden
   [
      'type'               => 'hidden',
      'name'               => '...',   // required if id is not declared
      'id'                 => '...',   // optional
      'required'           => '...',   // optional
      'required_message'   => '...',   // optional
      'value'              => '...'    // optional
   ],
   
   // number
   [
      'type'               => 'number',
      'name'               => '...',   // required if id is not declared
      'label'              => '...',   // required
      'decimal'            => '...',   // optional
      'id'                 => '...',   // optional
      'max'                => '...',   // optional
      'max_length'         => '...',   // optional
      'min'                => '...',   // optional
      'min_length'         => '...',   // optional
      'placeholder'        => '...',   // optional
      'required'           => '...',   // optional
      'required_message'   => '...',   // optional
      'step'               => '...',   // optional
      'value'              => '...'    // optional
   ],
   
   // password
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
   
   // radio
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
   
   // select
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
   
   // text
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
   
   // textarea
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
