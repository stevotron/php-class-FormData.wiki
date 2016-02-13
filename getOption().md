*v.1.2.0*

```php
$FormData->getOption($name, $option_id);
```


# Inputs

`$name` *required*
* The field name as set with [[setField()|setField()]] or [[setFields()|setFields()]]

`$option_id` *required*
* An ID as set with [[setField()|setField()]] or [[setFields()|setFields()]]


# Description

Returns the value of the option or `NULL` if the ID does not exist.


# Returns

A string, the same as `$FormData->getField($name, 'option', $option_id)`.


# Exceptions

None


# Notes

See [[getField()|getField()]] for details on retrieving other field parameters.
