A Thread is a thread of execution in a program. Kiwi allows an application to have multiple threads of execution running concurrently on all platforms except DOS.

## Thread Class Methods
| Method | Description | 
| ------------- | ------------- |
| Thread.**start()** | Causes this thread to begin execution |
| Thread.**pause**(ms as Long) | Causes the currently executing thread to sleep (temporarily cease execution) for the specified number of milliseconds, subject to the precision and accuracy of system timers and schedulers. The thread does not lose ownership of any monitors. |
| Thread.**run()** | If this thread was constructed using a separate Runnable run object, then that Runnable object's run method is called otherwise, this method does nothing and returns. |
| Thread.**isAlive()** | Returns true if this thread is alive otherwise false. A thread is alive if it has been started and has not yet died. |
| Thread.**getName()** | Return the Thread's name |
| Thread.**setName**(newName as String) | Changes the name of this thread to be equal to the argument "newName". |

## Thread Examples

### Example - Simple Thread Start
The following example code starts a thread and keeps the program running until the thread finishes.<br>

**Keep in mind:** In order to start a Thread using Kiwi we need to **declare a Runnable object**. The Runnable object should be implemented by any Type whose instances are intended to be executed by a thread. The type must define a method of no arguments called **run()**. After we declare the Runnable object (runnable1 for our example) we pass a new instance of it to the thread. To start the thread we simply call the Thread.start() method.

```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\threading.bi" ' Include Kiwi's Threading package

' Declare a new Runnable Object. A threads needs a Runnable
' in order to start
Type Thread1_Process extends Runnable 
	Declare Sub run()
End Type

Sub Thread1_Process.run()
	for i as Integer = 0 to 9
		print i
		sleep(1000)
	next
	print "Thread 1 Finished" ' This prints after fKeepRunning turns to false
End Sub

' Initialize a new runnable object and pass it to a new thread
Dim runnable1 as Thread1_Process
Dim thread1 as Thread = Thread(runnable1)
thread1.start() ' Start the thread

while(thread1.isAlive() = false)
	' Wait for thread to start
wend

while(thread1.isAlive() = true)
	' Wait for thread to finish
wend
```

### Example - Simple Thread Showing Time

The following example code creates a new Thread that prints Date and Time every 1000ms. The program waits for the user to press any key in order to terminate the thread.

```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\threading.bi" ' Include Kiwi's Threading package
#include once "kiwi\time.bi" ' Include Kiwi's Threading package

Dim Shared fKeepRunning as Boolean = true
Dim tmpStr as String

print "Press Enter to exit"
print ""

' Declare a new Runnable Object. A threads needs a Runnable
' in order to start
Type Thread1_Process extends Runnable 
	Declare Sub run()
End Type

Sub Thread1_Process.run()
	Dim cal as Calendar = Calendar()
	while (fKeepRunning)
		print cal.getTime().toString() 
		sleep(1000)
	wend
	print "Thread 1 Finished" ' This prints after fKeepRunning turns to false
End Sub

' Initialize a new runnable object and pass it to a new thread
Dim runnable1 as Thread1_Process
Dim thread1 as Thread = Thread(runnable1)
thread1.start() ' Start the thread

while(thread1.isAlive() = false)
	' Wait for thread to start
wend

print "Thread 1 is live: " & thread1.isAlive()

' Wait for user input in order to terminate the program.
' To terminate the program set fKeepRunning = false
input "", tmpStr
fKeepRunning = false

' Wait for thread 1 to exit
print "Waiting for thread to finish..."
while thread1.isAlive()
	' Wait for thread to finish
wend

print "Thread 1 is live: " & thread1.isAlive()
```
