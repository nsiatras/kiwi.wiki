## ArrayList

The ArrayList class is a resizable array which can be found in the kiwi.util.ArrayList.bi file.<br>

ArrayList can hold elements of FreeBasic standard types ([Byte](https://documentation.help/FreeBASIC/KeyPgByte.html), [UByte](https://documentation.help/FreeBASIC/KeyPgUbyte.html), [Short](https://documentation.help/FreeBASIC/KeyPgShort.html), [UShort](https://documentation.help/FreeBASIC/KeyPgUshort.html), [Long](https://documentation.help/FreeBASIC/KeyPgLong.html), [Ulong](https://documentation.help/FreeBASIC/KeyPgUlong.html), [Integer](https://documentation.help/FreeBASIC/KeyPgInteger.html), [UInteger](https://documentation.help/FreeBASIC/KeyPgUinteger.html), [LongInt](https://documentation.help/FreeBASIC/KeyPgLongint.html), [ULongInt](https://documentation.help/FreeBASIC/KeyPgUlongint.html), [Single](https://documentation.help/FreeBASIC/KeyPgSingle.html), [Double](https://documentation.help/FreeBASIC/KeyPgDouble.html), [Boolean](https://documentation.help/FreeBASIC/KeyPgBoolean.html), [String](https://documentation.help/FreeBASIC/KeyPgString.html)) and [Object](https://documentation.help/FreeBASIC/KeyPgObject.html). To use other types, you must call the DefineArrayList macro before you initialize an array of that type.

**Example with FreeBasic Standard Type**s
```
#include once "kiwi\lang\System.bi"
#include once "kiwi\util\ArrayList.bi"

Dim myList as ArrayList_String

myList.add("Hello")
myList.add("World!")
myList.add("This")
myList.add("is")
myList.add("an")
myList.add("ArrayList")
myList.add("for")
myList.add("FreeBasic")

print "Arraylist contains " & myList.size() & " elements"
print ""

for i as Integer = 0 to myList.size()-1
	print "Element " & i &" = " & myList.get(i)
next i
```

**Example with Non Standard Type**

