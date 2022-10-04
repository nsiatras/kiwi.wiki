# Overview
In this tutorial, we'll look at one of the most fundamental mechanisms in Kiwi — thread synchronization.
We'll first discuss some essential concurrency-related terms and methodologies.
And we'll develop a simple application where we'll deal with concurrency issues, with the goal of better understanding wait() and notify().

## Thread Synchronization in Kiwi
In a multithreaded environment, multiple threads might try to modify the same resource. Not managing threads properly will of course lead to consistency issues. One tool we can use to coordinate actions of multiple threads in Kiwi is guarded blocks. Such blocks keep a check for a particular condition before resuming the execution.

```mermaid
graph TD;
    Thread1(Thread #1) --> KObject.wait(<b>KObject.wait</b><br><i>Thread pauses until an <br>other thread calls</i> <b>KObject.notify</b>);
    KObject.wait --> Continue(Thread continues...);
    
    Thread2(Thread #2)--> KObject.notify;
```

With that in mind, we'll make use of the following:


* [KObject.wait()](https://github.com/nsiatras/kiwi/wiki/kiwi.lang.KObject#kobjectwait) to suspend a thread
* [KObject.notify()](https://github.com/nsiatras/kiwi/wiki/kiwi.lang.KObject#kobjectnotify) to wake a thread up

## Thread Synchronization Example
The following example s**ynchronizes the program's main thread and "My Thread"**. The program's main thread will wait for "My Thread" to finish. This "wait until method" is achieved using the wait() and notify() methods of the fWaitForThreadToFinish KObject.

```freebasic
#include once "kiwi\kiwi.bi"

Dim Shared fWaitForThreadToFinish as KObject

Type Thread1_Process extends Runnable 
    public:
        Declare Sub run()
End Type

Sub Thread1_Process.run()
    for i as Integer = 1 to 10
        print Thread.currentThread().getName() & " " & i
        Thread.pause(1000)
    next
    
    ' Notify fWaitForThreadToFinish
    fWaitForThreadToFinish.notify()
End Sub

Dim runnable1 as Thread1_Process
Dim thread1 as Thread = Thread(runnable1, "My Thread")
thread1.start() ' Start thread1

' Wait for fWaitForThreadToFinish to get notified
fWaitForThreadToFinish.wait()
```

