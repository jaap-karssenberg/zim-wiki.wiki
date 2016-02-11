[This page is in progress.]

Use the procedure and code on this page to:

* Configure the `outlook:` URI scheme in Windows to open a message in Microsoft Outlook by its GUID.
* Create a button in the Microsoft Outlook message view to "Copy Zim Link" for this message to the clipboard, as an [interwiki link](http://www.zim-wiki.org/manual/Help/Links.html).
* Configure an `outlook?` interwiki link context in Zim.

# Background

If you want to create hyperlinks to your Microsoft Outlook messages in Zim, there are three obstacles:

1. Microsoft Outlook responds to an `outlook:` URI scheme, but this scheme is not installed into the Windows desktop shell by default.
2. Zim does not recognize `SCHEMENAME:ID` as a URL; it thinks its a page name. `outlook://GUID` is not a valid Microsoft Outlook message URI; there must be no `//`.
3. Microsoft Outlook provides no GUI action to copy the current message's URI to the clipboard.

# Procedure Overview

We will do the following:

1. Create a Visual Basic macro in Microsoft Outlook, linked to a button on the message view form, that will copy the current message as Zim link looking like this: `[[outlook?MESSAGEID|Outlook: SUBJECT (SENDER)]]`.
2. Create a Zim interwiki link configuration that maps `outlook?` links to a hidden fake URI scheme looking like this: `outlookzim://MESSAGEID`.
3. Create a Windows Desktop URI configuration for the `outlookzim:` URI scheme and the standard (but missing) `outlook:` URI scheme.
4. Create a VBScript shell script file to handle fake `outlookzim:` URI scheme and send the message ID to Outlook using the correct `outlook:MESSAGEID` URI format.

