*v1.2.0*  
*v1.0.0* - if not using `$option_id`

```php
$FormData->getField($name, $param, $option_id);
```


# Inputs

`$name` *optional*
* Defaults to `NULL`, if set then details of requested field is returned

`$param` *optional*
* Defaults to `NULL`, if set `$name` must be set - the requested field's parameter is returned

`$option_id` *optional*
* Defaults to `NULL`, if set `$name` must be set and `$param` must be 'option' - requested option's value is returned


# Description

Returns field data as an object. Either the complete field data, a specific field's data or a field's parameter value.


# Returns

> Returned parameter names will be lowercase with hyphens, underscores and spaces removed, regardless of how they were submitted. This is a result of the class being able to understand PascalCase, camelCase and snake_case.


### Complete field list

If no input, then an object containing all fields and parameters is returned. For example,

```php
$result = $FormData->getField();
```

`$result` is an object,

```
(
   first-name => (
      type            => text
      label           => First name
      id              => first-name
      maxlength       => 50
      required        => 1
      requiredmessage => We'd love to know your first name!
   )
   number => (
      type     => number
      label    => Favourite multiple of 5
      id       => number
      max      => 100
      min      => 0
      required => 1
      step     => 5
   )
   colour => (
      type => select
      label => Favourite colour
      id => colour
      option => (
         0 => (
            0 => 1
            1 => Red
         )
         1 => (
            0 => 2
            1 => Yellow
         )
         2 => (
            0 => 3
            1 => Blue
         )
      )
      required => 1
   )
   ok => (
      type             => checkbox
      label            => Are you OK?
      checkboxvalue    => yes
      checkboxvaluealt => no
      id               => ok
   )
)
```


### Specific field data

If just `$name` is set then an object of all that field’s parameters and values is returned, or `NULL` if field does not exist. For example, 

```php
$result = $FormData->getField('colour');
```

`$result` is an object,

```
(
   type => select
   label => Favourite colour
   id => colour
   option => (
      0 => (
         0 => 1
         1 => Red
      )
      1 => (
         0 => 2
         1 => Yellow
      )
      2 => (
         0 => 3
         1 => Blue
      )
    )
   required => 1
)
```


### A single parameter

If both `$name` and `$param` are set then the field’s parameter value is returned, or `NULL` if field or field’s parameter does not exist. For example, 

```php
$result = $FormData->getField('colour', 'label');
```

`$result` is a string,

```
Favourite colour
```

### An option's value

If `$name` is set, `$param` is 'option' and `$option_id` is set then the option's value is returned, or `NULL` if the ID does not exist. For example, 

```php
$result = $FormData->getField('colour', 'option', '2');
```

`$result` is a string,

```
Yellow
```

# Exceptions

An exception is thrown if `$option_id` is submitted when `$param` is not 'option'.


# Notes

When submitting a parameter name, `minLength`, `min_length`, `min-length` and `MinLength` are all equivalent.

If using `getField($name, 'value_clean')` an equivilent is `getClean($name)`.

If using `getField($name, 'option', $option_id)` an equivilent is `getOption($name, $option_id)`.
