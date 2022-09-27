The Calendar object is an abstract class that provides methods for converting between a specific instant in time and a set of fields calendar fields such as **YEAR**, **MONTH**, **DAY_OF_MONTH**, **HOUR**, and so on, and for manipulating the calendar fields, such as getting the date of the next week. An instant in time can be represented by a millisecond value that is an offset from midnight (00:00:00) January 1, 1970 00:00:00.000 Coordinated Universal Time (UTC)

## Calendar Class Methods
| Method | Description | 
| ------------- | ------------- |
|Calendar.**getTime()**| Returns a Date object representing this Calendar's time value .|
|Calendar.**getTimeInMillis()**| Returns this Calendar's time value in milliseconds.|
|Calendar.**createTime()**| Creates and return's a DateTime object according to the given time in milliseconds elapsed since midnight (00:00:00), January 1st, 1970, Coordinated Universal Time (UTC) and the Calendar's TimeZone.|