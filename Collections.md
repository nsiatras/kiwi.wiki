## ArrayList

The ArrayList class is a resizable array which can be found in the **kiwi.util.ArrayList.bi** file.<br>

ArrayList can hold elements of FreeBasic standard types ([Byte](https://documentation.help/FreeBASIC/KeyPgByte.html), [UByte](https://documentation.help/FreeBASIC/KeyPgUbyte.html), [Short](https://documentation.help/FreeBASIC/KeyPgShort.html), [UShort](https://documentation.help/FreeBASIC/KeyPgUshort.html), [Long](https://documentation.help/FreeBASIC/KeyPgLong.html), [Ulong](https://documentation.help/FreeBASIC/KeyPgUlong.html), [Integer](https://documentation.help/FreeBASIC/KeyPgInteger.html), [UInteger](https://documentation.help/FreeBASIC/KeyPgUinteger.html), [LongInt](https://documentation.help/FreeBASIC/KeyPgLongint.html), [ULongInt](https://documentation.help/FreeBASIC/KeyPgUlongint.html), [Single](https://documentation.help/FreeBASIC/KeyPgSingle.html), [Double](https://documentation.help/FreeBASIC/KeyPgDouble.html), [Boolean](https://documentation.help/FreeBASIC/KeyPgBoolean.html), [String](https://documentation.help/FreeBASIC/KeyPgString.html)) and [Object](https://documentation.help/FreeBASIC/KeyPgObject.html).
<br><br>
To use other **Non Standard FreeBasic types**, you must call the DefineArrayList macro before you initialize an array of that type. Read the second example on this page to learn more.

## ArrayList Class Methods
| Method | Description | 
| ------------- | ------------- |
| ArrayList.**add**(byref e as list_type)| Appends the specified element to the end of this list.|
| ArrayList.**remove**(byval index as Integer)| Removes the element at the specified position in this list and returns it|
| ArrayList.**set**(byval index as integer, byref element as list_type) | Replaces the element at the specified position in this list with the specified element and returns the element previously at the specified position.|
| ArrayList.**size**()| Returns the number of elements in this ArrayList.|
| ArrayList.**isEmtpty**()| Returns true if this ArrayList contains no elements.|
| ArrayList.**removeAll**()| Removes all of the elements from this ArrayList. The ArrayList will be empty after this call returns.|



### Example with FreeBasic Standard Types
```
#include once "kiwi\lang\System.bi"
#include once "kiwi\util\ArrayList.bi"

' In this example we will create an ArrayList that holds String.
' String is a FreeBasic Standard Type variable

' Initialize a new ArrayList for String elements
Dim myStringArrayList As ArrayList_String Ptr = new ArrayList_String()

' Add Data To myStringArrayList
myStringArrayList->add("FreeBasic")
myStringArrayList->add("Basic")
myStringArrayList->add("Array")
myStringArrayList->add("List")

print "ArrayList contains " & myStringArrayList->size() & " elements"
print ""

print "Array List Data:"
for i as Integer = 0 to myStringArrayList->size()-1
	print "Element " & i &" = " & myStringArrayList->get(i)
next i

' In case you do not need myStringArrayList then
' you can use "Delete" to remove it from memory
Delete myStringArrayList
```

### Example with Non Standard Types
```
#include once "kiwi\lang\System.bi"
#include once "kiwi\util\ArrayList.bi"

' In this example we will create an ArrayList that holds Students
Type student
	firstName as String
	lastName As String
End Type

' Define a new ArrayList type that hold's student
DefineArrayList(student)

' Initialize a new ArrayList to hold students
Dim students As ArrayList_Student Ptr = new ArrayList_Student()

Dim student1 As student
student1.firstName = "Nikos"
student1.lastName = "Siatras"
students->Add(student1) ' Add student1 to students ArrayList

Dim student2 As student
student2.firstName = "Elon"
student2.lastName = "Musk"
students->Add(student2) ' Add student2 to students ArrayList

print "Students ArrayList contains " & students->size() & " elements"
print ""

print "Students: "
for i as Integer = 0 to students->size()-1
	print "Student " & i & " = " & students->get(i).firstName &" " & students->get(i).lastName 
next i
```
