
Need to put a few sentences here about the technical reasons why in windows, the copy/paste operation stops working with the current version of zim's UI libraries. After suffering with this for years, I tried my hand making a custom script to do the "copy" part and got something working. If you are not having this problem (you press ctrl-c in zim but it doesn't actually copy selected text), then you are lucky, or on Linux.

Make a custom tool with command: 

`"C:/Program Files/AutoHotkey/autohotkey.exe" C:/Users/desposito/Documents/autohotkey/zim-custom-tools/zim-launch-misc.ahk copy-work-around %T`

Note the quotes used around the 1st argument, and also the forward slashes throughout. 

Now the [auto hotkey](https://autohotkey.com/) script. (yes, my anti-virus tool doesn't like ahk either)

Well I can't paste this directly, so I will put it on git somewhere and give a link...
