A list of all parameters that can be used with [[setField()|setField()]]. See [[Field types and parameters|Field-types-and-parameters]] for an explanation of which field types can accept which parameters.


### checkbox_value

The value returned by a checked checkbox. Default is 1.


### checkbox_value_alt

The value returned if the checkbox is not checked. Default is NULL.


### decimal

Maximum number of decimal places allowed (negative values indicate trailing 0s – e.g. -3 means that 12000 is valid, 12001 is not)


### id

Element’s id attribute


### label

Used as text for label tag, also used for error messages


### max

For field type `number` – maximum number value    
For field type `select`, if multiple is `true` – maximum options to select (default is 1)


### max_length

Maximum number of characters allowed


### max_nl

Maximum number of consecutive new lines allowed in copy (`textarea` only)


### min

For field type `number` – minimum number value.  
For field type `select`, if multiple is `true` – minimum options that must be selected (default is 1)


### min_length

Minimum number of characters allowed


### multiple

A select’s multiple attribute. Accepts boolean(`true`, `false`), integer (`1`, `0`) or string (`true`, `false`)


### name

Element’s name attribute


### option

An array of options to use in `select` or for `radio`. Key is used as ID.


### placeholder

For an `input` element, sets the placeholder attribute.  
For a `select` element, if no option is pre-selected a “Please choose…” message is displayed by default, or the placeholder value.


### required

Element's required attribute.  
Accepts boolean(`true`, `false`), integer (`1`, `0`) or string (`true`, `false`)


### required_message

The message to return if field is required and empty.  
If not set a default message of “{label} is required” is used.


### rows

Number of rows to display for a `textarea`.


### step

Step for numbers, as accepted by html input (“any” or positive floating point number)


### value

Element’s value attribute, or which option(s) to pre-select for a select element.
