The idea to this plugin was born out of the need that whenever I have a meeting with a large number
of participants, it was quite an effort to add all participants as tags (people tag) into my meeting notes,
even by using my auto completion plugin ;)

Usually, I open the MS Outlook invitation, switch to scheduling assistant and then copy the list of all attendees into the zim page.

Then I get such a list:
Güven, Ugur Murat;Doe, John;Doe, Jane; and many more;

As my people tags have this pattern @LastnameFirstname I was able to do a quick hack by using the linesorting plugin
(thanks to Norfcran for the plugin), which worked quite ok.

As you can see, even my full name does not fit into that pattern, as I have a middle name ;). In addition, some entries had additional information in brackets next to the name -> Doe, John (Whatever).

 Then I thought: ‘What if others have other data, where the delimiter is not semicolon?’

 Long story short:

*  You are able to select the delimiter
*  Set the source and the destination pattern
*  Set filters to remove anything from the tags, now with * as wildcard.
   Following works: (\*) or <\*> removes everything within () or <> including the brackets.
   Or something like \*@ or @\*

*  Compare the data with existing tags and select similar instead

The current implementation allows this:

Source pattern: %Ln%, %Fn%, %Mn% (-> free to use any delimiter, free to use any text in between %%, pattern needs to reflect the source data’s pattern)

Target pattern: %Ln%%Fn% (-> free to use order, free to use any delimiter which Zim allows, text used between %% needs to be the same as in source pattern, pattern is case sensitive)

Click this link and save the page as a file (Text2Tags.py) into the plugins folder of Zim Wiki

[Text2Tags](https://bugs.launchpad.net/zim/+bug/1482984/+attachment/4442738/+files/Text2Tags.py)

Within Windows, the plugins folder is here (Zim Version > 0.62): %appdata% and then \Roaming\zim\data\zim\plugins

[go back](https://github.com/jaap-karssenberg/zim-wiki/wiki/Plugins)