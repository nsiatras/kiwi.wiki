The FileInputStream obtains **input bytes from a file** in a file system. What files are available depends on the host environment.

The FileInputStream class exists in the **kiwi/io/FileInputStream.bi** file.

## FileInputStream Class Methods

| Method | Description | 
| ------------- | ------------- |
| FileInputStream .**OpenStream()**| Opens a file Input Stream and returns true if file exists and can be read |
| FileInputStream .**CloseStream()**| Closes the file Input Stream |
| FileInputStream .**read()**| Reads a single byte. Returns the byte read, or -1 if the end of the stream has been reached |
| FileInputStream .**reset()**| Resets the stream and the file can be readed again.|

## FileInputStream Examples

### Example - Read a file into a Byte array
The following example code will reads a file byte-by-byte into a Byte array.
```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\io.bi" ' Include Kiwi's IO package

' Initialize the file to read and a FileInputStream
Dim myFile as File = File("C:\Users\nsiat\Desktop\MyFile.zip")
Dim reader as FileInputStream = FileInputStream(myFile) 

Dim byteCounter as LongInt = 0

' Try to open the Stream
if reader.OpenStream() = true then

    ' Create an array to hold file bytes
    ' Caution: This array has to be declared as Ubyte
    Dim fileData(myFile.getSize()) as UByte

    Dim byteRead as Integer = reader.read()
    while (byteRead > - 1)
		byteCounter += 1 
		fileData(byteCounter) = CAST(Byte, byteRead)
		byteRead = reader.read()
    wend
    
    ' Close the Stream
    reader.CloseStream()
    
    print "Total bytes read: " & byteCounter
else
    print "Unable to open the file!"
end if 
```