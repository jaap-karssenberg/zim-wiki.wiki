
Need to put a few sentences here about the technical reasons why in windows, the copy/paste operation stops working with the current version of zim's UI libraries. After suffering with this for years, I tried my hand making a custom script to do the "copy" part and got something working. If you are not having this problem (you press ctrl-c in zim but it doesn't actually copy selected text), then you are lucky, or on Linux.

Make a custom tool with command: 

`"C:/Program Files/AutoHotkey/autohotkey.exe" C:/Users/desposito/Documents/autohotkey/zim-custom-tools/zim-launch-misc.ahk copy-work-around %T`

Note the quotes used around the 1st argument, and also the forward slashes throughout. 

Now the code for the [auto hotkey](https://autohotkey.com/) script. (yes, my anti-virus tool doesn't like ahk either)

`#NoEnv  ; Recommended for performance and compatibility with future AutoHotkey releases.
#Warn  ; 
SendMode Input  ; Recommended for new scripts due to its superior speed and reliability.
SetWorkingDir %A_ScriptDir%  ; Ensures a consistent starting directory.
SetBatchLines -1 ; run as fast as possible

expectedParmCnt=2
if 0 < %expectedParmCnt% 
{
    MsgBox,%A_ScriptName% requires at least %expectedParmCnt%  incoming parameters but it only received %0%.
    ExitApp
}

taskNm=%1%

if (taskNm == "jira0")
{
    parm := %2%  ; Fetch the contents of the variable whose name is contained in A_Index.
    url0=https://trellis.atlassian.net/browse/%parm%
    run,%url0%
} else if (taskNm == "copy-work-around") {
    CLIPBOARD=%2%
    SplashTextOn, 100, 50, Zim Copy Workaround, copied to clipboard: %2%
    sleep, 500
    SplashTextOff
}
else 
    msgbox,unknown task: %taskNm%

ExitApp`



