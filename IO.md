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

## File Class Methods
| Method | Description | 
| ------------- | ------------- |
| File.**isFile**()| Returns true if and only if the file denoted by this abstract pathname exists and is a normal file, otherwise return false|
| File.**isDirectory**()| Returns true if and only if the file denoted by this abstract pathname exists and is a directory, otherwise return false|
| File.**exists**()| Returns true if and only if the file or directory denoted by this abstract pathname exists.|
| File.**canRead**()| Returns true if the application can read the file denoted by this abstract pathname.|
| File.**canWrite**()|  Returns true the application can write the file denoted by this abstract pathname.|