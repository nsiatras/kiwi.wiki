The FileReader object Reads text from character files using a default buffer size. Decoding from bytes to characters uses either a specified charset or the FreeBasic's default charset (Ascii).

The FileReader class exists in the **kiwi/io/FileWriter.bi** file.

## FileReader Class Methods

| Method | Description | 
| ------------- | ------------- |
| FileReader.**OpenStream()**| Opens a file Input Stream and returns true if file exists and can be read |
| FileReader.**CloseStream()**| Closes the file Input Stream |
| FileReader.**read()**| Reads a single character. Returns rhe character read, or -1 if the end of the stream has been reached |
| FileReader.**getEncoding()**| Returns the name of the character encoding being used by this stream.|
| FileReader.**reset()**| Resets the stream and the file can be readed again.|

## File Reader Examples

### Example - Simple File Read

```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\io.bi" ' Include Kiwi's IO package

Dim filePath as String = "C:\Users\nsiat\Desktop\Test.txt"

' Create a FileReader in order to read out file
Dim reader as FileReader = FileReader(filePath)

' Read each char of the File and print it on screen
reader.OpenStream()
Dim c as Integer = reader.read()
while (c <> -1)
	print WChr(c);
	c = reader.read()
wend
reader.CloseStream()
```

### Example - Unicode File Read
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
if reader.OpenStream() = true then

    ' Read each char of the File and print it on screen
    Dim c as Integer = reader.read()
    while (c <> -1)
        print WChr(c);
        c = reader.read()
    wend

    ' Close the File
    reader.CloseStream()
else
    print "Unable to open the file! Check if file is saved as 'UTF-8-BOM'"
end if  
```