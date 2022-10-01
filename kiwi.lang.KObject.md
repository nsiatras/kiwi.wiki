KObject is the building block of Kiwi. Every **User Defined Type (UDT)** must **inherit KObject** in order to work properly with collections and other Kiwi's features.

KObject exists in **kiwi\lang\KObject.bi** file

## How to inherit KObject
In the following example we create a **Student** User Defined Type (UDT) in which we inherit KObject using the **extends** keyword.

```freebasic
#include once "kiwi\kiwi.bi"

' In this example we will create an ArrayList that holds Students
Type Student extends KObject ' Always inherit from KObject for all UDTs
	firstName as String
	lastName As String
	grade as Double
End Type
```

## KObject Class Methods
| Method | Description | 
| ------------- | ------------- |
| KObject.**wait()**| Causes the current thread to wait until it is awakened, typically by being notified or interrupted.|
| KObject.**notify()**| Wakes up a single thread that is waiting on this object's monitor. If any threads are waiting on this object, one of them is chosen to be awakened. The choice is arbitrary and occurs at the discretion of the implementation. A thread waits on an object's monitor by calling one of the wait methods.|
| KObject.**toString()**| Returns a string representation of this KObject.|
| KObject.**getUniqueID()**| Returns a unique Integer ID of this KObject|