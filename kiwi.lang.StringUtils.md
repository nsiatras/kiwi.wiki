StringUtils type contains methods for performing basic String functions.

## StringUtils.Split()
```freebasic 
Sub StringUtils.Split(byref stringToSplit as const String, byref delimeter as const String, result() as String)
```
Splits the textToSplit string into multiple Strings, given the delimiter that separates them and adds them to the result array.

**Example:**
```freebasic
#include once "kiwi\kiwi.bi"

Dim fStringToSplit as String = "Welcome###to###Free###Basic###!"
Dim fSplitParts () as String

' Splits  fStringToSplit using "###" as a delimeter
StringUtils.Split(fStringToSplit,"###",fSplitParts())

' Print the fSplitParts
for i as Integer = 0 to ubound(fSplitParts)
    print "Part no." & i & " = " & fSplitParts(i)
next
```

**OutPut:**
```
Part no.0 = Welcome
Part no.1 = to
Part no.2 = Free
Part no.3 = Basic
Part no.4 = !
```

## StringUtils.Join
```freebasic 
Function StringUtils.Join(stringArray() As Const String, Byref delimiter As String) As String
```
Returns a new String composed of copies of the stringArray() elements joined together with a copy of the specified delimiter.

**Example:**
```freebasic
#include once "kiwi\kiwi.bi"

Dim stringArray(0 to 2) as String
stringArray(0) = "Welcome"
stringArray(1) = "to"
stringArray(2) = "FreeBasic !"

' Join the array and print it on screen
print StringUtils.Join(stringArray(),",") 
```

**Output:**
```
Welcome,to,FreeBasic !
```