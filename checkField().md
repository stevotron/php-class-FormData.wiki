*(v.1.0.0)*

```php
$FormData->checkField($name, $input);
```


# Inputs

`$name` *required*
* The field name as set with [[setField()|setField()]] or [[setFields()|setFields()]]

`$input` *required*
* The submitted value to check


# Description

Checks that `$input` is valid for field `$name`.

Adds/updates parameters to field object, `value` and `value_clean`.

`value` is original submission by user  
`value_clean` is cleaned value (cleaning depends on field type, for example whitespace is trimmed)  


# Returns

If `$input` is invalid a user friendly message explaining the error is returned, otherwise `false` is returned.  Error messages are also stored in the class for retrieval later.


# Exceptions

Will throw an exception if field `$name` has not been set.


# Notes

Will add error data to class if needed, ready for retrieval with [[hasError()|hasError()]] or [[getErrorList()|getErrorList()]].
