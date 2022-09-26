A Thread is a thread of execution in a program. FreeBasic allows an application to have multiple threads of execution running concurrently on all platforms except DOS.

## Thread Class Methods
| Method | Description | 
| ------------- | ------------- |
| Thread.**start()** | Causes this thread to begin execution |
| Thread.**run()** | If this thread was constructed using a separate Runnable run object, then that Runnable object's run method is called otherwise, this method does nothing and returns. |
| Thread.**isAlive()** | Returns true if this thread is alive otherwise false. A thread is alive if it has been started and has not yet died. |
| Thread.**getName()** | Return the Thread's name |
| Thread.**setName**(newName as String) | Changes the name of this thread to be equal to the argument "newName". |