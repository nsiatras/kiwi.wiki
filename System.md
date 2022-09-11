## System.arraycopy(src(), srcPos, dest(), destPos, length)
Copies an array from the specified source array, beginning at the
specified position, to the specified position of the destination array.

@param src is the source array.
@param srcPos is the starting position in the source array.
@param dest is the destination array.
@param destPos is starting position in the destination data array.
@param length is the number of array elements to be copied.

Example Code:
```
#include once "kiwi\lang\System.bi"

Dim src(10) As String 
Dim dest(10) As String
Dim i as Integer

for i = 0 to 9
	src(i) = "String #" & str(i)
next

System.arraycopy(src(),0,dest(), 0 , 10)

For i As Integer = 0 To Ubound(dest)-1
	Print dest(i)
Next i
```

## System.currentTimeSeconds
Returns a date serial containing the system's date and time at execution time.

Example Code:
```
#include once "kiwi\lang\System.bi"

print System.currentTimeSeconds
```

## System.lineSeparator
Returns the system-dependent line separator string.
On UNIX systems, it returns "\n" on Microsoft Windows systems it returns "\r\n".

Example Code:
```
#include once "kiwi\lang\System.bi"
print System.lineSeparator
```


