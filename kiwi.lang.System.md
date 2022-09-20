## [Function] System.currentTimeSeconds()
**Return Type:** [Long](https://documentation.help/FreeBASIC/KeyPgLong.html)<br>
**Description:** Returns the number of **seconds** elapsed since midnight (00:00:00), January 1st, 1970, Coordinated Universal Time (UTC), according to the system clock.

**Example Code:**
```freebasic
#include once "kiwi\lang\System.bi"

print System.currentTimeSeconds()
```

## [Function] System.currentTimeMillis()
**Return Type:** [LongInt](https://documentation.help/FreeBASIC/LongInt.html)<br>
**Description:** Returns the number of **milliseconds** elapsed since midnight (00:00:00), January 1st, 1970, Coordinated Universal Time (UTC), according to the system clock.

**Example Code:**
```freebasic
#include once "kiwi\kiwi.bi"

print System.currentTimeMillis()
```

## [Function] System.lineSeparator()
**Return Type:** [String](https://documentation.help/FreeBASIC/KeyPgString.html)<br>
**Description:** Returns the system-dependent line separator string. On UNIX systems, it returns "\n" on Microsoft Windows systems it returns "\r\n".

**Example Code:**
```freebasic
#include once "kiwi\kiwi.bi"

print System.lineSeparator()
```

## [Sub] System.arraycopy()<br>
**Declaration:** 
```freebasic 
Sub System.arraycopy overload(src() As Type, srcPos as Integer, dest() As Type, destPos as Integer, length as Integer)
```

**Description:** Copies an array from the specified source array, beginning at the specified position, to the specified position of the destination array.

**Parameters:**<br>
@param **src** is the source array.<br>
@param **srcPos** is the starting position in the source array.<br>
@param **dest** is the destination array.<br>
@param **destPos** is starting position in the destination data array.<br>
@param **length** is the number of array elements to be copied.<br>


**Example Code:**

```freebasic
#include once "kiwi\kiwi.bi"

'This example code will add 10 strings to array src and 
'copy them to array dest using the System.arrayCopy method.

Dim src(0 to 9) As String 
Dim dest(0 to 9) As String

for i as Integer = 0 to 9
    src(i) = "String #" & str(i)
next

' Copy array src to dest
System.arraycopy(src(), 0, dest(), 0 , Ubound(dest)+1)

For i as Integer = 0 To Ubound(dest)
    Print dest(i)
Next i
```
