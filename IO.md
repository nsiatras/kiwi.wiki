## File

The File class is an abstract representation of file and directory pathnames.

### Example on how to declare a File
```
#include once "kiwi\lang\System.bi"
#include once "kiwi\io\File.bi"

' Declare a new file
Dim myFile as File = "C:\Users\nsiat\Desktop\Test.txt"

' Check if file exists and print the result
print "File exists: " & myFile.exists()
```