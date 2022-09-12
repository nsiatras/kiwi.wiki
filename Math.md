## Math.random()
Returns a double value with a positive sign, greater than or equal to 0 and less than 1.

**Example Code:**
```
#include once "kiwi\lang\System.bi"
#include once "kiwi\lang\Math.bi"

' Print a random number greater than or equal to 0 and less than 1
print Math.random()


' Print a random number greater than or equal to 200 and less than 400
Dim min as Integer = 200
Dim max as Integer = 400
print Math.random() *(max-min+1) + min
```

## Math.E
The Math.E value that is closer than any other to "e", the base of the natural logarithms.
**Example Code:**
```
#include once "kiwi\lang\System.bi"
#include once "kiwi\lang\Math.bi"

' Prints "e", the base of the natural logarithms
print Math.E
```

## Math.PI
The Math.E value that is closer than any other to "e", the base of the natural logarithms.
**Example Code:**
```
#include once "kiwi\lang\System.bi"
#include once "kiwi\lang\Math.bi"

' Prints "PI", the ratio of the circumference of a circle to its diameter
print Math.PI
```

