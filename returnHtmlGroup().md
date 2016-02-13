*v1.0.0*

```php
$FormData->returnHtmlGroup($name);
```


# Inputs

`$name` *required*
* A field name as set with [[setField()|setField()]] or [[setFields()|setFields()]]


# Description

Returns HTML/Bootstrap ready label and input.


# Returns

An HTML string.


# Exceptions

None


# Notes

Makes use of methods [[returnHtmlLabel()|returnHtmlLabel()]] and [[returnHtmlInput()|returnHtmlInput()]] in most situations.

If `$name` is not valid the string

```html
<div class="form-group"><strong style="color:red">(GRP:{field_name})</strong></div>
```

is returned where `{field_name}` is the field name HTML encoded.
