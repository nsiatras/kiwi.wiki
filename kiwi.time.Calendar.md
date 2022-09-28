The Calendar object provides methods for converting between a specific instant in time and a set of fields calendar fields such as YEAR, MONTH, DAY_OF_MONTH, HOUR, and so on, and for manipulating the calendar fields, such as getting the date of the next week. An instant in time can be represented by a millisecond value that is an offset from midnight (00:00:00) January 1, 1970 00:00:00.000 Coordinated Universal Time (UTC)

## Calendar Class Methods
| Method | Description | 
| ------------- | ------------- |
|Calendar.**getTime()**| Returns a Date object representing this Calendar's current time value .|
|Calendar.**getTimeInMillis()**| Returns this Calendar's current time value in milliseconds.|
|Calendar.**createTime**(timeInUTCMillis as LongInt)| Creates and return's a DateTime object according to the given time in milliseconds elapsed since midnight (00:00:00), January 1st, 1970, Coordinated Universal Time (UTC) and the Calendar's TimeZone.|

### Example - Get System's Current Date Time using a Calendar
The following example code initializes a Calendar using the default time zone and prints the system's current time to console.
 
```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\time.bi" 

' Initialize a Calendar using the default/system's time zone
Dim systemCalendar as Calendar = Calendar()

' Initialize a new DateTime,  assign the system's current DateTime 
' to it and print time to console
Dim computerTime as DateTime = systemCalendar.getTime()
print "System's Time: " & computerTime.toString()
```

### Example - Get Time from different Time Zones
The following code example initializes calendars for different time zones and prints the time of those zones to the console.

```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\time.bi" 

' Prints System's current date time
Dim systemCalendar as Calendar = Calendar()
Dim computerTime as DateTime = systemCalendar.getTime()
print "Your computer's Date Time is      " & computerTime.toString()

' Prints current date time in Athens/Greece
Dim athensGreeceCalendar as Calendar = Calendar(+3) '+3 UTC Time Zone
Dim timeInGreece as DateTime = athensGreeceCalendar.getTime()
print "Date Time in Athens/Greece is     " & timeInGreece.toString()

' Prints current date time in Berlin/Germany
Dim londonCalendar as Calendar = Calendar(+2) '+2 UTC Time Zone
Dim timeInLondon as DateTime = londonCalendar.getTime()
print "Date Time in Berlin/Germany is    " & timeInLondon.toString()
```

### Calendar - Advanced Example

```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\time.bi" 

' Print computer's clock timezone
Dim utcOffset as Integer = RealTimeClock.getUTCTimeZone()
print "System's Time Zone:     UTC " & iif(utcOffset>0 ,"+" & abs(utcOffset) , "-" & abs(utcOffset))
print ""

' Print UTC Time
Dim utcTime as DateTime = DateTime(System.currentTimeMillis())
print "UTC Time:               " & utcTime.toString()

' Create a calendar with computer's Time Zone and 
' print computer's date time
Dim systemCalendar as Calendar = Calendar(RealTimeClock.getUTCTimeZone())
Dim computerTime as DateTime = systemCalendar.getTime()
print "Computer's Time:        " & computerTime.toString()

' Create a calendar with Athens/Greece UTC+3 time zone
' and print date time of Athens/Greece
Dim athensGreeceCalendar as Calendar = Calendar(+3) '+3 UTC Time Zone
Dim timeInGreece as DateTime = athensGreeceCalendar.getTime()
print "Time in Athens/Greece:  " & timeInGreece.toString()

' Create a calendar with Berlin/Germany UTC+2 time zone
' and print date time of Berlin/Germany
Dim londonCalendar as Calendar = Calendar(+2) '+2 UTC Time Zone
Dim timeInLondon as DateTime = londonCalendar.getTime()
print "Time in Berlin/Germany: " & timeInLondon.toString()
```