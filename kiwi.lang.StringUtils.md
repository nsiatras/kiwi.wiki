StringUtils type contains methods for performing basic String functions.

## [Sub] StringUtils.Split()
**Declaration:** 
```freebasic 
Sub StringUtils.Split(byref stringToSplit as const String, byref delimeter as const String, result() as String)
```
**Description:** Splits the textToSplit string into multiple Strings, given the delimiter that separates them and adds them to the result array.

**Example Code:**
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

## [Function] StringUtils.Join
**Declaration:** 
```freebasic 
Function StringUtils.Join(stringArray() As Const String, Byref delimiter As String) As String
```
**Description:**  Returns a new String composed of copies of the stringArray() elements joined together with a copy of the specified delimiter.

**Example Code:**
```freebasic
#include once "kiwi\kiwi.bi"

Dim stringArray(0 to 2) as String
stringArray(0) = "Welcome"
stringArray(1) = "to"
stringArray(2) = "FreeBasic !"

' Join the array and print it on screen
print StringUtils.Join(stringArray(),",") ' This will output "Welcome,to,FreeBasic !"
```