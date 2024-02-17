
# Array
``` autohotkey

veg := ["Asparagus", "Broccoli", "Cucumber"]
Loop veg.Length
    MsgBox veg[A_Index]

; Enumerate the array's contents:
For index, value in MyArray
    MsgBox "Item " index " is '" value "'"
    
; Same thing again:
For value in MyArray
    MsgBox "Item " A_Index " is '" value "'"
```
# Object
``` autohotkey

Coord := {X: 13, Y: 240}

or
Coord:= Object()
Coord.X:=13
Corrd.Y:=240
```
# Map
``` autohotkey
MyMap := Map("ten", 10, "twenty", 20, "thirty", 30)
For key, value in MyMap
    MsgBox key ' = ' value

Coord := {X: 13, Y: 240}

```