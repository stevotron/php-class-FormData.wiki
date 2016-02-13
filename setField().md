*v1.0.0*

```php
$FormData->setField($parameters);
```


# Inputs

`$parameters` *required*
* An array of data where the keys are parameters.


# Description

Sets field parametters ready for checking against an input, or for HTML output.


# Returns

`true` on success.


# Exceptions

Will throw an exception if any invalid parameters are submitted or required parameters omitted.


# Notes

Set multiple fields simultaniously with [[setFields()|setFields()]].  

Every field must have the parameters `name` and `type`. (If `name` is omitted `id` will be checked and used instead if present). The `type` parameter determines what other parameters are accepted/required, see reference pages Field parameter list for descriptions and Field types and parameters for which parameters each type accepts.
