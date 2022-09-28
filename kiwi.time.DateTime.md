Kiwi's DateTime object represents a specific instant in time, with millisecond precision. It is recommended to initialize DateTime objects using a calendar

### Example - Print System's Date Time
A basic DateTime example in order to print system's current Date-Time
```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\time.bi" 

' Print's system's current Date Time
Dim dt as DateTime = DateTime(System.currentTimeMillis())
print dt.toString()
```