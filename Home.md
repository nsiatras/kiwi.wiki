This Wiki, through simple examples, will try to explain the use of Kiwi's features. In case you need further information, do not hesitate to create an Issue.

## The KOBject
The building block of Kiwi is the [KObject](https://github.com/nsiatras/kiwi/blob/main/kiwi/lang/KObject.bi) (Kiwi Object). Each and every [UDT](https://www.freebasic.net/wiki/CatPgUserDefTypes) (User Defined Type) must inherit KObject in order to work properly with Kiwi features, like Collections. The following example shows how you can declare a simple Student UTD that inherits KObject.
```freebasic
#include once "kiwi\kiwi.bi"

' In this example we will create an ArrayList that holds Students
Type Student extends KObject ' Always inherit from KObject for all UDTs
	firstName as String
	lastName As String
	grade as Double
End Type
```