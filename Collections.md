## ArrayList

The ArrayList class is a resizable array which can be found in the kiwi.util.ArrayList.bi file.<br>

ArrayList can hold elements of FreeBasic standard types ([Byte](https://documentation.help/FreeBASIC/KeyPgByte.html), [UByte](https://documentation.help/FreeBASIC/KeyPgUbyte.html), [Short](https://documentation.help/FreeBASIC/KeyPgShort.html), [UShort](https://documentation.help/FreeBASIC/KeyPgUshort.html), [Long](https://documentation.help/FreeBASIC/KeyPgLong.html), [Ulong](https://documentation.help/FreeBASIC/KeyPgUlong.html), [Integer](https://documentation.help/FreeBASIC/KeyPgInteger.html), [UInteger](https://documentation.help/FreeBASIC/KeyPgUinteger.html), [LongInt](https://documentation.help/FreeBASIC/KeyPgLongint.html), [ULongInt](https://documentation.help/FreeBASIC/KeyPgUlongint.html), [Single](https://documentation.help/FreeBASIC/KeyPgSingle.html), [Double](https://documentation.help/FreeBASIC/KeyPgDouble.html), [Boolean](https://documentation.help/FreeBASIC/KeyPgBoolean.html), [String](https://documentation.help/FreeBASIC/KeyPgString.html)) and [Object](https://documentation.help/FreeBASIC/KeyPgObject.html).
<br><br>
To use other **Non Standard FreeBasic types**, you must call the DefineArrayList macro before you initialize an array of that type. Read the second example on this page to learn more.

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

' In this example we will create an ArrayList that holds Student.
' Student is an object 
'----------------------------------------------------------------------
'----------------------------------------------------------------------
' Create a Student object
type Student extends object

	public:
		declare constructor()
		declare constructor(firstName as String, lastName as String)
		declare function getFirstName() as String
		declare function getLastName() as String
	
	protected:
		fFirstName as String
		fLastName as String
end type

constructor Student()

end constructor

constructor Student(firstName as String, lastName as String)
	this.fFirstName = firstName
	this.fLastName = lastName
end constructor

function Student.getFirstName() as String
	return this.fFirstName
end function

function Student.getLastName() as String
	return this.fLastName
end function
'----------------------------------------------------------------------
'----------------------------------------------------------------------

' Define a new ArrayList type for our Application
DefineArrayList(Student)

' Initialize a new ArrayList_Student 
Dim studentsList as ArrayList_Student 

' Initialize students
Dim student1 as Student = Student("Nikos","Siatras")
Dim student2 as Student = Student("James","Gosling")
Dim student3 as Student = Student("Elon ","Musk")

' Add Students to our ArrayList (studentsList) 
studentsList.add(student1)
studentsList.add(student2)
studentsList.add(student3)

' Print a Student from the ArrayList
print "Student #1 is " & studentsList.get(0).getFirstName() & " " & studentsList.get(0).getLastName()
```
