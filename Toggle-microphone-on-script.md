The goal of this script is to turn on the microphone. If the Powerscribe window is active, this is simply an F4 keypress. But, if your PACS window is active you would have to click on the Powerscribe window then press F4.

The following code accomplishes this

````
; Microphone Toggle
#IfWinExist PowerScribe
+F3::
KeyWait, Shift, T2
IfWinActive PowerScribe
{
Send, {f4}
} 
else
{
MouseGetPos,,, id
WinGetTitle, title, ahk_id %id%
If title contains PowerScribe
{
WinActivate PowerScribe
Send, {f4}
}
else
{
WinActivate PowerScribe
Send, {f4}
WinActivate ahk_id %id%
}
}
return
#IfWinExist
````
Others have suggested using the ControlSend command as shown in the following example. The 10.RICHEDIT50W.app.0.3ce0bb8_r13_ad11 in the command below changes when Powerscribe is updated. 
````; Next Field
#IfWinExist PowerScribe
+F1::
IfWinActive PowerScribe
{
SendInput, {tab}
}
else
{
ControlSend,WindowsForms10.RICHEDIT50W.app.0.3ce0bb8_r13_ad11, {Tab}, PowerScribe
}
return
#IfWinExist````