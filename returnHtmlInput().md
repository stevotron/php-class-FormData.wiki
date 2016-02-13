*v1.0.0*

```php
$FormData->returnHtmlInput($name);
```


# Inputs

`$name` *required*
* A field name as set with [[setField()|setField()]] or [[setFields()|setFields()]]


# Description

Returns bootstrap ready form input for requested field name.  
Includes `checkbox`, `input`, `select`, `textarea` and list of `radio` buttons.


# Returns

An HTML string


# Exceptions

None


# Notes

If field name is invalid, will return 
```html
<strong style="color:red">Invalid field name ({html_encoded_field_name})</strong>
```
