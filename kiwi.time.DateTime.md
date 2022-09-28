Kiwi's DateTime object represents a specific instant in time, with millisecond precision. It is recommended to initialize DateTime objects using a calendar

## DateTime Class Methods
| Method | Description | 
| ------------- | ------------- |
|DateTime.**setTime**(millis as LongInt)|Sets this DateTime object to represent a point in time that is milliseconds after January 1, 1970 00:00:00 GMT.|

### Example - Print System's Date Time
A basic DateTime example in order to print system's current Date-Time
```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\time.bi" 

' Print's system's current Date Time
Dim dt as DateTime = DateTime(System.currentTimeMillis())
print dt.toString()
```