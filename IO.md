# File

The File class is an abstract representation of file and directory pathnames. Kiwi's File type can be found under **kiwi/io/File.bi** path

The File class can be found at **kiwi/io/File.bi** file.<br>

## File Class Methods
| Method | Description | 
| ------------- | ------------- |
| [Function] File.**isFile()**| Returns **true** if and only if the file denoted by this abstract pathname exists and is a normal file, otherwise return **false**|
| [Function] File.**isDirectory()**|Returns **true** if and only if the file denoted by this abstract pathname exists and is a directory, otherwise return **false**|
| [Function] File.**exists()**| Returns **true** if and only if the file denoted by this abstract pathname exists and is a normal file, otherwise return **false**|
| [Function] File.**canRead()**| Returns **true** if and only if the file specified by thisabstract pathname exists and can be read by the application. Otherwise it returns **false**|
| [Function] File.**canWrite()**| Returns **true** if and only if the file system actually contains a file denoted by this abstract pathname and the application is allowed to write to the file.Otherwise it returns **false**

## File Examples

### Simple File Declaration
```freebasic
#include once "kiwi\kiwi.bi"

' Declare a new file
Dim myFile as File = File("C:\Users\nsiat\Desktop\Test.txt")

' Check if file exists and print the result
print "File exists: " & myFile.exists()
```

### Create a new File
```freebasic
#include once "kiwi\kiwi.bi"

Dim result as Boolean

' Declare a new file
Dim myFile as File = File("C:\Users\nsiat\Desktop\Test.txt")

' Try creating the file
result = myFile.createNewFile()

' Check if file has been created
if result = true then
	print "File " & myFile.getPath() & " has been created!"
else
	print "Unable to create file " & myFile.getPath() & "!"
end if
```

### Delete a File
```freebasic
#include once "kiwi\kiwi.bi"

Dim result as Boolean = false

' Declare a new file
Dim myFile as File = File("C:\Users\nsiat\Desktop\Test.txt")

' Check if file exists and delete it
if myFile.exists() then
	result = myFile.deleteFile()
end if

if result = true then
	print "File " & myFile.getPath() & " has been deleted!"
else
	print "Unable to delete file " & myFile.getPath()
end if
```

### Check if Path leads to a File or a Directory
```freebasic
#include once "kiwi\kiwi.bi"

' Declare a new file
Dim myFile as File = File("C:\Users\nsiat\Desktop\Test.txt")

' Check if path leads to a file
if myFile.isFile() then
	print "Path " & myFile.getPath() & " leads to a file"
end if

' Check if path leads to a directory
if myFile.isDirectory() then
	print "Path " & myFile.getPath() & " leads to a directory"
end if
```

### List Files inside a directory
```freebasic
#include once "kiwi\kiwi.bi"

' Declare a new file
Dim myDirectory as File = File("C:\Users\nsiat\Desktop\")

Dim filesInDirectory() as File 			' This array holds the files included in the directory
myDirectory.listFiles(filesInDirectory())	' List all files from the directory to filesInDirectory() array

print "Files count: " & ubound(filesInDirectory) + 1

for i as Integer = 0 to ubound(filesInDirectory)
	print "File " & i & " " & filesInDirectory(i).getPath()
next
```

## File Class Methods

| Method | Description | 
| ------------- | ------------- |
| File.**isFile()**| Returns true if and only if the file denoted by this abstract pathname exists and is a normal file, otherwise return false|
| File.**isDirectory()**| Returns true if and only if the file denoted by this abstract pathname exists and is a directory, otherwise return false|
| File.**exists()**| Returns true if and only if the file or directory denoted by this abstract pathname exists.|
| File.**canRead()**| Returns true if the application can read the file denoted by this abstract pathname.|
| File.**canWrite()**|  Returns true if the application can write the file denoted by this abstract pathname.|
| File.**createNewFile()**| Atomically creates a new, empty file named by this abstract pathname if and only if a file with this name does not yet exist.|
| File.**deleteFile()**| Deletes the file or directory denoted by this abstract pathname.|
| File.**setPathName(pathname as String)**| Sets the abstract pathname of this File instance|
| File.**getPath(pathname as String)**| Converts abstract pathname into a pathname string and returns it.|
| File.**listFiles(files() as File)**| Returns an array of Files contained in the directory denoted by this |

# FileReader

The FileReader object Reads text from character files using a default buffer size. Decoding from bytes to characters uses either a specified charset or the platform's default charset.



