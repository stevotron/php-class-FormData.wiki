*v.1.5.0*

```php
$FormData->hasChanged($name);
```


# Inputs

`$name` *required*
* The field name as set with [[setField()|setField()]] or [[setFields()|setFields()]]


# Description

Checks for a difference between the field's value before and after the form submission is checked. The two values can also be compared using [[getField()|getField()]]. For example,

```php 
if ($FormData->hasChanged($name)) {
  // field has changed
}
```

is equivalent to,

```php 
if ($FormData->getField($name, 'value_original') !== $FormData->getField($name, 'value_clean')) {
  // field has changed
}
```


# Returns

`null` if field has not yet been checked, otherwise `true` or `false` depending on change status.

# Exceptions

Will throw an exception if field `$name` has not been set.