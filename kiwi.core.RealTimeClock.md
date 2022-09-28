The RealTime clock object provides methods for getting systemr's time and Timezone. Kiwi's System and time features uses the RealTimeClock in order to provide Date & Time accurately.

## [Function] RealTimeClock.getUTCTimeZone()
**Return Type:** [Integer](https://documentation.help/FreeBASIC/KeyPgInteger.html)<br>
**Description:** Returns the system's offset, in hours, from the Coordinated Universal Time (UTC +0)<br>

**Example Code:**
```freebasic
#include once "kiwi\kiwi.bi"

' Print computer's clock timezone
Dim utcOffset as Integer = RealTimeClock.getUTCTimeZone()
print "System's Time Zone: UTC " & iif(utcOffset>0 ,"+" & abs(utcOffset) , "-" & abs(utcOffset))
```

## [Function] RealTimeClock.getUTCTimeZoneTitle()
**Return Type:** [String](https://documentation.help/FreeBASIC/KeyPgString.html)<br>
**Description:** Returns the system's Time Zone title<br>

**Example Code:**
```freebasic
#include once "kiwi\kiwi.bi"

' Print computer's Time Zone Time
print RealTimeClock.getUTCTimeZoneTitle()
```