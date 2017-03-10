# tasklist plugin with tag autocompletion

I added an extra tag entry field with auto completion into the tasklist plugin which makes it easier to select tags.

In addition you can now select several tags by using the STRG key. Keep STRG pressed and multi select with the mouse.

[2017-03-07]
I enhanced the tasklist plugin a little further.

#Changelog:
Within the dialog, there are now 2 additional columns available for Tags and Comments. The text within
the comment column is auto wrapped.

I removed the tags from the tasks and display them within the additional tag column.

The comments to tasks (from the comments plugin) are now collected as well and displayed within the comments column.

Example:

[] Implement the possiblity to tick tasks within the plugin [d:2017-03-31] @GüvenMurat
   * comment: [2017-03-07]> Additional column needed
   * comment: [2017-03-07]> Ask Jaap about the index implementation

I also integrated following plugins into the tasklist plugin:
* Tag auto completion
* Task comment
* Task Due date



Click this link and save the page as a file into the plugins folder of Zim Wiki


[tasklist.py] (https://bugs.launchpad.net/zim/+bug/1349906/+attachment/4835175/+files/tasklist.py) (for ZimWiki >= V0.61)

Within Windows, the plugins folder is here (Zim Version > 0.62): %appdata% and then \Roaming\zim\data\zim\plugins

[go back](https://github.com/jaap-karssenberg/zim-wiki/wiki/Plugins)