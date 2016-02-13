*v1.0.0*

```php
$FormData->setError($name, $message, $prepend_message);
```


# Inputs

`$name` *required*
* The field name to assign the error to.

`$message` *optional*
* The error message to be displayed for the field

`$prepend_message` *optional*
* Defaults to `true`, boolean expected. Determines if `$message` is prepended with the field's `label` value.


# Description

Set an error for a field, or a generic error for the form.

If only `$name` is submitted then the field will be marked as having an error but nothing will be added to the message array. If the only errors logged have been set this way then [[getErrorList()|getErrorList()]] will return a single error stating “Errors have been found but no messages have been generated”.

If `$name` is `NUL`L then `$message` must be a string and will be added to the end of the error array.

If `$name` and `$message` are both valid strings then the error message will be assigned to the relevant field in the same way automatic checking works. By default the field name (set with [[setField()|setField()]]) will be prepended to the message. Set `$prepend_message` to `false` avoid this. For example, if the field's `label` is ‘Colour’ and `$message` is ‘must be red or blue’, then the saved message will be ‘Colour must be red or blue’.

Note that each time this method is used, any existing field error messages for `$name` will be overwritten.


# Returns

`true` on completion.


# Exceptions

Will throw an exception if `$name` does not match an existing form field or is not `NULL`. Also if `$message` is not a string or `true`.
