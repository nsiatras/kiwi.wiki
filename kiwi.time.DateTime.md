Kiwi's DateTime object represents a specific instant in time, with millisecond precision. It is recommended to initialize DateTime objects using a calendar

## DateTime Class Methods
| Method | Description | 
| ------------- | ------------- |
|DateTime.**setTime**(millis as LongInt)|Sets this DateTime object to represent a point in time that is milliseconds after January 1, 1970 00:00:00 GMT.|
|DateTime.**getTime()**|Returns the number of milliseconds since January 1, 1970, 00:00:00 UTC represented by this Date object|
|DateTime.**getTimeZoneOffset()**|Returns the offset, in hours, between this date instance and the Coordinated Universal Time (UTC).|
|DateTime.**setTimeZoneOffset**(hours as Integer)|Sets the offset, in hours, between this date instance and the Coordinated Universal Time (UTC)|
|DateTime.**toString()**|Converts this DateTime object to a String of the form: ddd mmm yyyy hh:nn:ss. For example "Tue Jul 08 1986 18:30:25"|


## Example - Print System's Date Time
A basic DateTime example in order to print system's current Date-Time
```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\time.bi" 

' Print's system's current Date Time
Dim dt as DateTime = DateTime(System.currentTimeMillis())
print dt.toString()
```