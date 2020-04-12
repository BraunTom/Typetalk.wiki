If the types are available the following checks are being made.

### Assignments
* Does the given value match the type of the variable

### Method calls
* Does the receiver understand the message (that makes the use of doesNotUnderstand: currently invalid)
* Does the given arguments match the declared types of the method

### Returns
* Does the return type match the method type (gets checked in BlockClosures too)