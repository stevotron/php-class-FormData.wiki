*v1.3.0*

```php
$FormData->setValue($name, $value);
```


# Inputs

`$name` *required*
* The field name to insert into.

`$value` *required*
* The value to insert.


# Description

Sets field parameter `value` for an existing field. An existing `value` may or may not be set and will be replaced with the new `$value`.


# Returns

`true` on success.


# Exceptions

Will throw an exception if field `$name ` does not exist.


# Notes

`$value` is type cast to `string`.

Using [[setValue()|setValue()]] does not affect the field parameter `value_clean`.

If unsetting values you can use [[clearValues()|clearValues()]] to clear all values.