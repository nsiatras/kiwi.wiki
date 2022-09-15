StringUtils type contains methods for performing basic String functions.

## StringUtils.Split(stringToSplit as String, delimeter as String, result() as String)
Splits the textToSplit string into multiple Strings, given the delimiter that separates them and adds them to the result array.

Example Code:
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