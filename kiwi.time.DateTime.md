Kiwi's DateTime object represents a specific instant in time, with millisecond precision. <br>
<b>It is highly recommended to initialize DateTime objects using a Kiwi's [Calendar](https://github.com/nsiatras/kiwi/wiki/kiwi.time.Calendar) object.</b>

## DateTime Class Methods
| Method | Description | 
| ------------- | ------------- |
|DateTime.**setTime**(millis as LongInt)|Sets this DateTime object to represent a point in time that is milliseconds after January 1, 1970 00:00:00 GMT.|
|DateTime.**getTime()**|Returns the number of milliseconds since January 1, 1970, 00:00:00 UTC represented by this Date object|
|DateTime.**getTimeZoneOffset()**|Returns the offset, in hours, between this date instance and the Coordinated Universal Time (UTC).|
|DateTime.**setTimeZoneOffset**(hours as Integer)|Sets the offset, in hours, between this date instance and the Coordinated Universal Time (UTC)|
|DateTime.**addYears**(years as Double)| Adds or subtracts the specified amount of time to the given DateTime Object|
|DateTime.**addMonths**(months as Double)| Adds or subtracts the specified amount of time to the given DateTime Object|
|DateTime.**addDays**(days as Double)| Adds or subtracts the specified amount of time to the given DateTime Object|
|DateTime.**addHours**(hours as Double)| Adds or subtracts the specified amount of time to the given DateTime Object|
|DateTime.**addMinutes**(minutes as Double)| Adds or subtracts the specified amount of time to the given DateTime Object|
|DateTime.**addSeconds**(second sas Double)| Adds or subtracts the specified amount of time to the given DateTime Object|
|DateTime.**addMilliseconds**(ms as Double)| Adds or subtracts the specified amount of time to the given DateTime Object|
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

## Example - Convert UTC Time to other Time Zone
The following example will convert a UTC +0 Timestamp to UTC +3 timestamp.

```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\time.bi" 

' The following timestamp is from Wed Sep 28 2022 06:40:39 UTC +0
Dim timeStampUTC as LongInt = 1664347239101

' Print the utcTime
Dim utcTime as DateTime = DateTime(timeStampUTC,0) ' UTC +0
print utcTime.toString()

' Convert the timeStampUTC to Athens/Greece timezone and print to console
Dim timeInAthens as DateTime = DateTime(timeStampUTC, 3)' UTC +3
print timeInAthens.toString()
```

## Example - Add and Substract specified Time amount from DateTime
```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\time.bi" 

' The following timestamp is from Wed Sep 28 2022 06:40:39 UTC +0
Dim timeStampUTC as LongInt = 1664347239101

' Add time to timeStampUTC 
Dim utcTime as DateTime = DateTime(timeStampUTC, 0)

utcTime.add(DateTime.YEAR, 10)
utcTime.add(DateTime.MONTH, 2)
utcTime.add(DateTime.WEEK, 2)
utcTime.add(DateTime.DAY, 5)
utcTime.add(DateTime.HOUR, 4)
utcTime.add(DateTime.MINUTE, 45)
utcTime.add(DateTime.SECOND, 10)
utcTime.add(DateTime.MILLISECOND, 20)

print utcTime.toString() ' This prints Sun Jan 16 2033 11:25:49 UTC +0
```