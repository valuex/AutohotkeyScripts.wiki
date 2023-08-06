# Class
https://www.autohotkey.com/boards/viewtopic.php?f=83&t=100917
``` Autohotkey
1:: Highlight.Notepad()
2:: Highlight.AutoHotkey()
3:: Highlight.DuckDuckGo()
4:: Highlight.Translate()


; This is a wrapper class.
; Use this class with dot notation without the first argument
; as in Highlight.myFunc(param1, param2, ...)
; The first argument will be the highlighted text.

class Highlight {
   static __Call(name, params) => Paste(%name%(Copy(), params*))
}

Copy() {
   s := ""
   SavedClip := ClipboardAll()
   A_Clipboard := ""             ; Must start off blank for detection to work
   Send '^c'
   if ClipWait(0.5)
      s := A_Clipboard
   A_Clipboard := SavedClip
   return s                      ; Allows the empty string ("") for side-effects
}

Paste(s) {
   if (s == "")
      return
   SavedClip := ClipboardAll()
   A_Clipboard := s
   Send '^v'
   Sleep 100                     ; Don't change Clipboard while it is pasted! (Sleep > 0)
   A_Clipboard := SavedClip      ; Restore original Clipboard
}

PasteSans() {
   SavedClip := ClipboardAll()   ; Text–only paste from Clipboard
   A_Clipboard := A_Clipboard    ; Convert to text
   Send '^v'                     ; For best compatibility: SendPlay
   Sleep 50                      ; Don't change Clipboard while it is pasted! (Sleep > 0)
   A_Clipboard := SavedClip      ; Restore original Clipboard
}

AutoHotkey(s) {
   Run "https://www.autohotkey.com/docs/AutoHotkey.htm"
   Sleep 1000
   Send "!s"
   Paste(s)
   Send "{Enter}"
}

DuckDuckGo(s) {
   Run "https://duckduckgo.com/?q=\" s
}

Notepad(s) {
   Run "notepad.exe",,, &_pid
   WinWait "ahk_pid" _pid
   return s
}

Translate(s) {
   Run "https://translate.google.com/?sl=auto&tl=en&text=" s
}
```