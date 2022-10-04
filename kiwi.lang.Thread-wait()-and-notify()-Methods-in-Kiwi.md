# Overview
In this tutorial, we'll look at one of the most fundamental mechanisms in Kiwi — thread synchronization.
We'll first discuss some essential concurrency-related terms and methodologies.
And we'll develop a simple application where we'll deal with concurrency issues, with the goal of better understanding wait() and notify().

# Thread Synchronization in Kiwi
In a multithreaded environment, multiple threads might try to modify the same resource. Not managing threads properly will of course lead to consistency issues. One tool we can use to coordinate actions of multiple threads in Kiwi is guarded blocks. Such blocks keep a check for a particular condition before resuming the execution.
With that in mind, we'll make use of the following:

* [KObject.wait()](https://github.com/nsiatras/kiwi/wiki/kiwi.lang.KObject) to suspend a thread
* [KObject.notify()](https://github.com/nsiatras/kiwi/wiki/kiwi.lang.KObject) to wake a thread up

# Thread Synchronization Example
```freebasic
#include once "kiwi\kiwi.bi"

Dim Shared fLockObject as KObject

Type Thread1_Process extends Runnable 
    public:
        Declare Sub run()
End Type

Sub Thread1_Process.run()
    while(true)
        fLockObject.wait()
        print "Wake:" & Thread.currentThread().getName()
    wend
End Sub

Type Thread2_Process extends Runnable 
    public:
        Declare Sub run()
End Type

Sub Thread2_Process.run()
    while(true)
        sleep(1000,1)    
        print "Sleep:" & Thread.currentThread().getName()
        fLockObject.notify()
    wend
End Sub

Dim runnable1 as Thread1_Process
Dim thread1 as Thread = Thread(runnable1,"Thread 1")
thread1.start() ' Start Thread1

Dim runnable2 as Thread2_Process
Dim thread2 as Thread = Thread(runnable2,"Thread 2")
thread2.start() ' Start Thread2

' Wait for user input to exit
sleep()

```

