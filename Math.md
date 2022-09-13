## Math.min(a,b)
Returns the greater of two values. Values can be [Byte](https://documentation.help/FreeBASIC/KeyPgByte.html), [UByte](https://documentation.help/FreeBASIC/KeyPgUbyte.html), [Short](https://documentation.help/FreeBASIC/KeyPgShort.html), [UShort](https://documentation.help/FreeBASIC/KeyPgUshort.html), [Long](https://documentation.help/FreeBASIC/KeyPgLong.html), [Ulong](https://documentation.help/FreeBASIC/KeyPgUlong.html), [Integer](https://documentation.help/FreeBASIC/KeyPgInteger.html), [UInteger](https://documentation.help/FreeBASIC/KeyPgUinteger.html), [LongInt](https://documentation.help/FreeBASIC/KeyPgLongint.html), [ULongInt](https://documentation.help/FreeBASIC/KeyPgUlongint.html), [Single](https://documentation.help/FreeBASIC/KeyPgSingle.html) and [Double](https://documentation.help/FreeBASIC/KeyPgDouble.html)

**Example Code:**
```freebasic
#include once "kiwi\lang\System.bi"
#include once "kiwi\lang\Math.bi"

Dim a as Double, b as Double
a = 3.14
b = 7.77

print Math.min(a,b)
```

## Math.max(a,b)
Returns the greater of two values. Values can be [Byte](https://documentation.help/FreeBASIC/KeyPgByte.html), [UByte](https://documentation.help/FreeBASIC/KeyPgUbyte.html), [Short](https://documentation.help/FreeBASIC/KeyPgShort.html), [UShort](https://documentation.help/FreeBASIC/KeyPgUshort.html), [Long](https://documentation.help/FreeBASIC/KeyPgLong.html), [Ulong](https://documentation.help/FreeBASIC/KeyPgUlong.html), [Integer](https://documentation.help/FreeBASIC/KeyPgInteger.html), [UInteger](https://documentation.help/FreeBASIC/KeyPgUinteger.html), [LongInt](https://documentation.help/FreeBASIC/KeyPgLongint.html), [ULongInt](https://documentation.help/FreeBASIC/KeyPgUlongint.html), [Single](https://documentation.help/FreeBASIC/KeyPgSingle.html) and [Double](https://documentation.help/FreeBASIC/KeyPgDouble.html)

**Example Code:**
```freebasic
#include once "kiwi\lang\System.bi"
#include once "kiwi\lang\Math.bi"

Dim a as Double, b as Double
a = 3.14
b = 7.77

print Math.max(a,b)
```

## Math.random()
Returns a double value with a positive sign, greater than or equal to 0 and less than 1.

**Example Code:**
```freebasic
#include once "kiwi\lang\System.bi"
#include once "kiwi\lang\Math.bi"

' Print a random number greater than or equal to 0 and less than 1
print Math.random()


' Print a random number greater than or equal to 200 and less than 400
Dim min as Integer = 200
Dim max as Integer = 400
print Math.random() *(max-min+1) + min
```

## Math.E
The Math.E value that is closer than any other to "e", the base of the natural logarithms.
**Example Code:**
```freebasic
#include once "kiwi\lang\System.bi"
#include once "kiwi\lang\Math.bi"

' Prints "e", the base of the natural logarithms
print Math.E
```

## Math.PI
The Math.E value that is closer than any other to "e", the base of the natural logarithms.
**Example Code:**
```freebasic
#include once "kiwi\lang\System.bi"
#include once "kiwi\lang\Math.bi"

' Prints "PI", the ratio of the circumference of a circle to its diameter
print Math.PI
```

