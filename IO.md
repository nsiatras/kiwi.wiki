# File

The File class is an abstract representation of file and directory pathnames. Kiwi's File type can be found under **kiwi/io/File.bi** path

The File class can be found at **kiwi/io/File.bi** file.<br>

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
| File.**listFiles(files() as File)**| Returns an array of Files contained in the directory denoted by this |
| File.**setPathName(pathname as String)**| Sets the abstract pathname of this File instance|
| File.**getPath(pathname as String)**| Converts abstract pathname into a pathname string and returns it.|
| File.**getSize()**| Returns the size of a file (in bytes)|
| File.**pathSeparator**| The system-dependent path-separator character, represented as a string for convenience.

## File Examples

### Simple File Declaration
```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\io.bi"

' Declare a new file
Dim myFile as File = File("C:\Users\nsiat\Desktop\Test.txt")

' Check if file exists and print the result
print "File exists: " & myFile.exists()
```

### Create a new File
```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\io.bi"

' Declare a new file
Dim myFile as File = File("C:\Users\nsiat\Desktop\Test.txt")

' Try creating the file
if myFile.createNewFile() = true then
	print "File " & myFile.getPath() & " has been created!"
else
	print "Unable to create file " & myFile.getPath() & "!"
end if
```

### Delete a File
```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\io.bi"

' Declare a new file
Dim myFile as File = File("C:\Users\nsiat\Desktop\Test2.txt")

' Check if file exists and  try delete it
if myFile.exists() then
	if myFile.deleteFile() then
		print "File " & myFile.getPath() & " has been deleted!"
	else
		print "Unable to delete file " & myFile.getPath()
	end if
else
	print "File doesn't exist!"
end if
```

### Check if Path leads to a File or a Directory
```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\io.bi"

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
#include once "kiwi\io.bi"

' Declare a new file 
Dim myDirectory as File = File(Environ("userprofile"))

Dim filesInDirectory() as File 				' This array holds the files included in the directory
myDirectory.listFiles(filesInDirectory())	' List all files from the directory to filesInDirectory() array

print "Files count: " & ubound(filesInDirectory) + 1

for i as Integer = 0 to ubound(filesInDirectory)
	print "File " & i & " " & filesInDirectory(i).getPath()
next
```


# FileReader

The FileReader object Reads text from character files using a default buffer size. Decoding from bytes to characters uses either a specified charset or the platform's default charset.


## FileReader Class Methods

| Method | Description | 
| ------------- | ------------- |
| FileReader.**OpenFile()**| Opens a file Input Stream and returns true if file exists and can be read |
| FileReader.**CloseFile()**| Closes the file Input Stream |
| FileReader.**read()**| Reads a single character. Returns rhe character read, or -1 if the end of the stream has been reached |
| FileReader.**getEncoding()**| Returns the name of the character encoding being used by this stream.|
| FileReader.**reset()**| Resets the stream and the file can be readed again.|

## File Reader Examples

### Simple File Read example

```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\io.bi" ' Include Kiwi's IO package

Dim filePath as String = "C:\Users\nsiat\Desktop\Test.txt"

' Create a FileReader in order to read out file
Dim reader as FileReader = FileReader(filePath)

' Read each char of the File and print it on screen
reader.OpenFile()
Dim c as Integer = reader.read()
while (c <> -1)
	print WChr(c);
	c = reader.read()
wend
reader.CloseFile()
```

### Unicode File Read
```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\io.bi" ' Include Kiwi's IO package

' Create an instance of a new File
Dim myFile as File = File("C:\Users\nsiat\Desktop\Test.txt")

' Initialize the charset to use during file read
Dim charsetToUse as Charset = Charset.forName("utf-8") 

' Create a FileReader
Dim reader as FileReader = FileReader(myFile, charsetToUse)

' Try to open the file
if reader.OpenFile() = true then

    ' Read each char of the File and print it on screen
    Dim c as Integer = reader.read()
    while (c <> -1)
        print WChr(c);
        c = reader.read()
    wend

    ' Close the File
    reader.CloseFile()
else
    print "Unable to open the file! Check if file is saved as 'UTF-8-BOM'"
end if 
```


