## System.arraycopy(src(), srcPos, dest(), destPos, length)<br>
Copies an array from the specified source array, beginning at the
specified position, to the specified position of the destination array.
<br><br>
@param **src** is the source array.<br>
@param **srcPos** is the starting position in the source array.<br>
@param **dest** is the destination array.<br>
@param **destPos** is starting position in the destination data array.<br>
@param **length** is the number of array elements to be copied.<br>

**Example Code:**
```freebasic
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

**Example Code:**
```freebasic
#include once "kiwi\lang\System.bi"

print System.currentTimeSeconds
```

## System.lineSeparator
Returns the system-dependent line separator string.
On UNIX systems, it returns "\n" on<br>Microsoft Windows systems it returns "\r\n".

**Example Code:**
```freebasic
#include once "kiwi\lang\System.bi"
print System.lineSeparator
```


