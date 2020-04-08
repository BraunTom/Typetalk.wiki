## Syntax
To declare a type you write a ```=>``` followed by the type behind code that declares variables.  
Namely these are: 
* message arguments
* temp definitions
* Block arguments

The type has to be an existing class in the Smalltalk image or one of the [Keywords](https://github.com/BraunTom/Typetalk/wiki/Keywords).

To declare a method type you write a ```==>``` behind the message pattern. Unfortunately the normal typedeclaration has to be different because otherwise you could not differ if you declare the method type or the type of the last argument (foo: bar => Number; Does the method foo or the argument bar have the type Number)