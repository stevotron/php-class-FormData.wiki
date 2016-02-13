*v1.0.0*

```php
$FormData->hasError($name);
```

# Inputs

`$name` *optional*
* Defaults to `NULL`, otherwise must be a valid field name


# Description

Check for errors on all or individual fields. Will return a user friendly error description for individual field checks.


# Returns

If `$name` is set, will return a user friendly description of the error if one exists or `false` if there is no error.  

If `$name` is `NULL`, returns `false` if no errors have been found, otherwise `true`.  

For example, if the field 'first-name' has an error `hasError('first-name')` would return,

```
First name must be less than 50 characters long
```

# Exceptions

Will through an exception if `$name` is not a field name.


# Notes

See [[setError()|setError()]] for setting custom errors.  
Use [[getErrorList()|getErrorList()]] to retrieve all error messages simultaneously.