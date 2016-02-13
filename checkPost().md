*v.1.0.0*

```php
$FormData->checkPost();
```


# Inputs
None


# Description

Iterates through all fields that have been set with [[setField()|setField()]] or [[setFields()|setFields()]] and searches `$_POST` for variables with the same name.

Uses [[checkField()|checkField()]] to perform checks.


# Returns

`true` if there were no errors, `false` if errors were found.


# Exceptions

None


# Notes

Any errors and messages are held within the class and can be retrieved using [[hasError()|hasError()]] or [[getErrorList()|getErrorList()]].