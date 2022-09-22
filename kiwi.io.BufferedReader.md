BufferedReader reads text from a character-input stream, buffering characters so as to provide for the efficient reading of characters, arrays, and lines.

CAUTION: **Although the following code example explains how to read a Unicode file, BufferedReader does not currently support Unicode text files.**

## BufferedReader Class Methods

| Method | Description | 
| ------------- | ------------- |
| FileReader.**OpenStream()**| Opens a file Input Stream and returns true if file exists and can be read |
| FileReader.**CloseStream()**| Closes the file Input Stream |
| FileReader.**hasNextLine()**| Returns true if this BufferedReader has a next line to read.|
| FileReader.**readLine()**|Reads a line of text.  A line is considered to be terminated by any one of a line feed ('\n'), a carriage return ('\r'), a carriage return followed immediately by a line feed, or by reaching the end-of-file (EOF).|

## BufferedReader Examples

### Example - Read a File line-by-line using a BufferedReader
```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\io.bi" ' Include Kiwi's IO package

' Initialize a File and a FileReader
Dim myFile as File = File("C:\Users\nsiat\Desktop\Test.txt")
Dim myReader as FileReader = FileReader(myFile, Charset.forName("utf-8"))

' Initialize a BufferedReader. The BufferedReader will be used to
' read the text file line-by-line
Dim bReader as BufferedReader = BufferedReader(myReader)

if bReader.OpenStream() = true then
	while bReader.hasNextLine()
		print bReader.readLine() ' Print each line of the text file
	wend
	bReader.CloseStream() ' Close the Stream
else
	print "Unable to open the file! Check if file is saved as 'UTF-8-BOM'"
end if
```