*v.1.1.0*

```php
$FormData->getClean($name);
```


# Inputs

`$name` *required*
* The field name as set with [[setField()|setField()]] or [[setFields()|setFields()]]


# Description

Returns the cleaned value, only available after checking has taken place.


# Returns

A string, the same as `$FormData->getField($name, 'value_clean')`.


# Exceptions

None


# Notes

See [[getField()|getField()]] for details on retrieving other field parameters.
