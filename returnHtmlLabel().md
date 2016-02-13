*v1.0.0*

```php
$FormData->returnHtmlLabel($name);
```

# Inputs

`$name` *required*
* A field name as set with [[setField()|setField()]] or [[setFields()|setFields()]]


# Description

Returns Bootstrap ready form label for requested field name.


# Returns

An HTML string.


# Exceptions

None


# Notes

If `$name` does not match a field name will return,

```html
<strong style="color:red">LBL:{html_encoded_field_name}</strong> 
```