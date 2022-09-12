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