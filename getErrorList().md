*v.1.0.0*

```php
$FormData->getErrorList($html_ready);
```


# Inputs

`$html_ready` *optional*
* Boolean, defaults to `false`. Determines if an object is returned or an HTML string.


# Description

Returns a list of errors, either as an object or HTML ready.


# Returns

If there are no errors, `false` is returned.


### An object of all errors

If `$html_ready` is `false` an object is returned, keys will be field name and values will be a user friendly description of each error. Only fields with errors are returned. For example,

```
(
   first-name => First name is required,
   surname    => Surname must be less than 25 characters
)
```


### An HTML error string

If `$html_ready` is `true` a string will be returned containing each error description separated by `<br \>`.
Each line of the description gets passed through `htmlspecialchars()`. For example,

```html
First name is required<br />Surname must be less than 25 characters
```


# Exceptions

None
