If no data type is declared currently it is possible to infer data types in two cases:

### Method type
All returns have the same return type, so we can use this type as type for the the method


### TempVariable type
The type of a tempVariable is set to the last assigned value.
Example:
```
| foo |
foo := 5.
foo stringOperation. " => does not understand stringOperation"
foo numberOperation.
foo := 'Hello world'.
foo stringOperation. 
foo numberOperation. " => does not understand numberOperation"
```