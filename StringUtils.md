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