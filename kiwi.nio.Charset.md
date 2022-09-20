This is the Charset Type of Kiwi. It exists inside the **kiwi\nio\Charset.bi** file.

## Charset Class Methods

| Method | Description | 
| ------------- | ------------- |
| Charset.**forName(charsetName as String)**| Returns a new Charset instance|
| Charset.**getCharsetName()**| Returns the charset's name|

## Charset Example
```freebasic
#include once "kiwi\kiwi.bi"

' Initialize a new UTF8 charset
Dim utf8Charset as Charset = Charset.forName("utf8")
```
