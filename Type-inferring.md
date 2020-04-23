If no data type is declared currently it is possible to infer data types in two cases:

### Method type
All returns have the same return type, so we can use this type as type for the the method


### TempVariable type
The type of a tempVariable is set to the last assigned value.  

Examples:
```
| foo |
foo := 5.
foo stringOperation. " => Number does not understand stringOperation"
foo numberOperation. "last seen type is number => ok"
foo := 'Hello world'.
foo stringOperation. "last seen type is string => ok"
foo numberOperation. " => String does not understand numberOperation"
```

A Block makes it harder to infer type.
```
| foo |
foo := 5.
true 
     ifTrue: [foo := 10].
foo numberOperation. "ok because we assigned a number inside the block => type cannot change"
true 
     ifTrue: [foo := 'Hello world'].
foo numberOperation  "foo could have changed type (we can see it is a string, but the inferrer in not as smart now) => String does not understand numberOperation"
```