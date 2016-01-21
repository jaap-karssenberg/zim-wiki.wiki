In Widows 8, 8.1, and 10 (?) with a "high DPI" display, GTK apps' text looks fuzzy because GTK doesn't handle Windows' new API for dealing with pixel density in the displays.

To fix this in Zim, start with Zim running. Right-click on the taskbar entry for Zim.

![](http://i.imgur.com/41bAvcK.png)

Right-click on the Zim in the popup menu.

![](http://i.imgur.com/mG02hA0.png)

Open the "Properties" dialog box. Go to the "Compatibility" tab. Turn on the "Disable display scaling on high DPI settings" checkbox.

![](http://i.imgur.com/A6pr7p2.png)

Click "OK" and restart Zim.

This should work for all GTK apps, not just Zim. It looks to me like the fonts are the same size, just not blurry anymore.

[Before screenshot](http://i.imgur.com/GwybSUn.png) | [After screenshot](http://i.imgur.com/Dvrk2Ju.png)