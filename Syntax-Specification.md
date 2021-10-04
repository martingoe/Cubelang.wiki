# Syntax Specification

### Variables
Variables can be defined by using the `var` keyword. Both the type and the value are optional but at least one must be provided.
An example looks like the following:
```
var variable = 0;
```
or with the type:
```
var variable: i32 = 0;
```

### Types
There are three different aspects to types. 

The first one is primitives. In Cubelang, there are currently the following primitives: `i8, i16, i32, i64, char`. They may be referenced in the code by their respective name.

The second aspect is arrays. The user may define (multidimensional) arrays. The syntax to do so looks like the following:
```
[type: amount]
```
If the user wanted to define a 2d-array of i32s, they would use the following:
```
[[i32: columns]: rows]
```

The third and last aspect is struct types. The user can define structs which include other types. The compiler does however currently experience problems when combining structs and arrays. This is currently a WIP.

When using a struct type, the user may use the defined name like in the following:
```
var x: definedStructName;
```
