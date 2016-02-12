[This page is in progress.]

Main author: Brendan Kidwell (find me on the Zim mailing list or in the Zim chat room)

Use the procedure and code on this page to:

* Configure the `outlook:` URI scheme in Windows to open a message in Microsoft Outlook by its GUID.
* Create a button in the Microsoft Outlook message view to "Copy Zim Link" for this message to the clipboard, as an [interwiki link](http://www.zim-wiki.org/manual/Help/Links.html).
* Configure an `outlook?` interwiki link context in Zim.

# Background

If you want to create hyperlinks to your Microsoft Outlook messages in Zim, there are three obstacles:

1. Microsoft Outlook responds to an `outlook:` URI scheme, but this scheme is not installed into the Windows desktop shell by default.
2. Zim does not recognize `SCHEMENAME:ID` as a URI; it thinks it is an internal page name. `outlook://GUID` is not a valid Microsoft Outlook message URI; there must be no `//`.
3. Microsoft Outlook provides no GUI action to copy the current message's URI to the clipboard.

# Overview

We will do the following:

1. Create a Visual Basic macro in Microsoft Outlook, linked to a button on the message view form, that will copy the current message as Zim link looking like this: `[[outlook?GUID|Outlook: SUBJECT (SENDER)]]`.
2. Create a Zim interwiki link configuration that maps `outlook?` links to a hidden fake URI scheme looking like this: `outlookzim://GUID`.
3. Create a Windows Desktop URI configuration for the `outlookzim:` URI scheme and the standard (but missing) `outlook:` URI scheme.
4. Create a VBScript shell script file to handle fake `outlookzim:` URI scheme and send the message ID to Outlook using the correct `outlook:GUID` URI format.

# Procedure

## 1. Create Visual Basic Macro in Microsoft Outlook

Open Microsoft Outlook and hit ALT-F11 to open the Visual Basic editor.

In the Projects page, right-click on Modules and insert two new Modules called `ClipboardAccess` and `ZimMacros`.

![](http://i.imgur.com/YwMSzod.png)

Paste the following into `ClipboardAccess`. This module provides a `SetClipboardText()` method needed by the other module.

```vbnet
Option Explicit

Private Declare Function OpenClipboard Lib "user32" (ByVal hwnd As Long) As Long
Private Declare Function CloseClipboard Lib "user32" () As Long
Private Declare Function EmptyClipboard Lib "user32" () As Long
Private Declare Function EnumClipboardFormats Lib "user32" (ByVal wFormat As Long) As Long
Private Declare Function GetClipboardFormatName Lib "user32" Alias "GetClipboardFormatNameA" (ByVal wFormat As Long, ByVal lpString As String, ByVal nMaxCount As Long) As Long
Private Declare Function RegisterClipboardFormat Lib "user32" Alias "RegisterClipboardFormatA" (ByVal lpString As String) As Long
'Note that we do not use the GetClipboardDataA declaration
'Public Declare Function GetClipboardData Lib "user32" Alias "GetClipboardDataA" (ByVal wFormat As Long) As Long
Private Declare Function GetClipBoardData Lib "user32" Alias "GetClipboardData" (ByVal wFormat As Long) As Long
Private Declare Function SetClipboardData Lib "user32" (ByVal wFormat As Long, ByVal hMem As Long) As Long
Private Declare Function GlobalLock Lib "kernel32" (ByVal hMem As Long) As Long
Private Declare Function GlobalUnlock Lib "kernel32" (ByVal hMem As Long) As Long
'NOTE: the lstrCpy declaration you get from the VB6 API Viewer is WRONG. It's version is this:
'Private Declare Function lstrcpy Lib "kernel32" Alias "lstrcpyA" (ByVal lpString1 As String, ByVal lpString2 As String) As Long
'The correct version for (at least for Windows 7 / 64-bit is this:
Private Declare Function lstrCpy Lib "kernel32" Alias "lstrcpyA" (ByVal lpString1 As Any, ByVal lpString2 As Any) As Long
Private Declare Function IsClipboardFormatAvailable Lib "user32" (ByVal wFormat As Long) As Long
Private Declare Function GlobalSize Lib "kernel32" (ByVal hMem As Long) As Long
Private Declare Function GlobalAlloc Lib "kernel32" (ByVal wFlags As Long, ByVal dwBytes As Long) As Long
Private Declare Function GlobalFree Lib "kernel32" (ByVal hMem As Long) As Long
Private Const GMEM_MOVEABLE = &H2
Private Const GMEM_ZEROINIT = &H40
Private Const GHND = (GMEM_MOVEABLE Or GMEM_ZEROINIT) 'Use for hwnd
Private Const NAME_MAX_LENGTH = 1024
Private Const APINULL = 0
Private Const CF_TEXT = 1 'Text format. Each line ends with a carriage return/linefeed (CR-LF) combination. A null character signals the end of the data. Use this format for ANSI text.
Private Const CF_BITMAP = 2 'A handle to a bitmap (HBITMAP).
Private Const CF_METAFILEPICT = 3 'Handle to a metafile picture format as defined by the METAFILEPICT structure. When passing a CF_METAFILEPICT handle by means of DDE, the application responsible for deleting hMem should also free the metafile referred to by the CF_METAFILEPICT handle.
Private Const CF_SYLK = 4 'Microsoft Symbolic Link (SYLK) format.
Private Const CF_TIFF = 6 'Tagged-image file format.
Private Const CF_DIF = 5 'Software Arts' Data Interchange Format.
Private Const CF_OEMTEXT = 7 'Text format containing characters in the OEM character set. Each line ends with a carriage return/linefeed (CR-LF) combination. A null character signals the end of the data.
Private Const CF_DIB = 8 'A memory object containing a BITMAPINFO structure followed by the bitmap bits.
Private Const CF_PALETTE = 9 'Handle to a color palette. Whenever an application places data in the clipboard that depends on or assumes a color palette, it should place the palette on the clipboard as well.
Private Const CF_PENDATA = 10 'Data for the pen extensions to the Microsoft Windows for Pen Computing.
Private Const CF_RIFF = 11 'Represents audio data more complex than can be represented in a CF_WAVE standard wave format.
Private Const CF_WAVE = 12 'Represents audio data in one of the standard wave formats, such as 11 kHz or 22 kHz PCM.
Private Const CF_UNICODETEXT = 13 'Unicode text format. Each line ends with a carriage return/linefeed (CR-LF) combination. A null character signals the end of the data.
Private Const CF_ENHMETAFILE = 14 'A handle to an enhanced metafile (HENHMETAFILE).
Private Const CF_HDROP = 15  'A handle to type HDROP that identifies a list of files. An application can retrieve information about the files by passing the handle to the DragQueryFile function.
Private Const CF_LOCALE = 16 'The data is a handle to the locale identifier associated with text in the clipboard. When you close the clipboard, if it contains CF_TEXT data but no CF_LOCALE data, the system automatically sets the CF_LOCALE format to the current input language. You can use the CF_LOCALE format to associate a different locale with the clipboard text.
Private Const CF_DIBV5 = 17 'A memory object containing a BITMAPV5HEADER structure followed by the bitmap color space information and the bitmap bits.
Private Const CF_DSPBITMAP = &H82 'Bitmap display format associated with a private format. The hMem parameter must be a handle to data that can be displayed in bitmap format in lieu of the privately formatted data.
Private Const CF_DSPENHMETAFILE = &H8E  'Enhanced metafile display format associated with a private format. The hMem parameter must be a handle to data that can be displayed in enhanced metafile format in lieu of the privately formatted data.
Private Const CF_DSPMETAFILEPICT = &H83 'Metafile-picture display format associated with a private format. The hMem parameter must be a handle to data that can be displayed in metafile-picture format in lieu of the privately formatted data.
Private Const CF_DSPTEXT = &H81 'Text display format associated with a private format. The hMem parameter must be a handle to data that can be displayed in text format in lieu of the privately formatted data.
Private Const CF_GDIOBJFIRST = &H300 'Start of a range of integer values for application-defined GDI object clipboard formats. The end of the range is CF_GDIOBJLAST.
Private Const CF_GDIOBJLAST = &H3FF 'See CF_GDIOBJFIRST.
Private Const CF_OWNERDISPLAY = &H80 'Owner-display format. The clipboard owner must display and update the clipboard viewer window, and receive the WM_ASKCBFORMATNAME, WM_HSCROLLCLIPBOARD, WM_PAINTCLIPBOARD, WM_SIZECLIPBOARD, and WM_VSCROLLCLIPBOARD messages. The hMem parameter must be NULL.
Private Const CF_PRIVATEFIRST = &H200 'Start of a range of integer values for private clipboard formats. The range ends with CF_PRIVATELAST. Handles associated with private clipboard formats are not freed automatically; the clipboard owner must free such handles, typically in response to the WM_DESTROYCLIPBOARD message.
Private Const CF_PRIVATELAST = &H2FF 'See CF_PRIVATEFIRST.

Public Property Get ClipboardFormatsAvailable() As Collection
    On Error GoTo ErrorHandler
    Dim thisClipboardFormat As Long
    Dim returnStringLength As Long
    Dim myCFAvailable As New Collection
    Dim clipBoardFormatName As String
    Dim clipboardFormat As clipboardFormat
    Dim success As Boolean
    success = OpenClipboard(0)
    If success Then
        thisClipboardFormat = 0
        thisClipboardFormat = EnumClipboardFormats(thisClipboardFormat)
        While thisClipboardFormat <> 0
            Set clipboardFormat = New clipboardFormat
            clipBoardFormatName = String$(NAME_MAX_LENGTH, vbNullChar)
            returnStringLength = GetClipboardFormatName(thisClipboardFormat, _
            clipBoardFormatName, Len(clipBoardFormatName))
            clipBoardFormatName = TrimNull(clipBoardFormatName)
            If clipBoardFormatName = "" Then
                clipBoardFormatName = BuiltInClipboardFormatName(thisClipboardFormat)
            End If
            clipboardFormat.Name = clipBoardFormatName
            clipboardFormat.Number = thisClipboardFormat
            myCFAvailable.Add clipboardFormat, clipboardFormat.Name
            thisClipboardFormat = EnumClipboardFormats(thisClipboardFormat)
        Wend
        Set ClipboardFormatsAvailable = myCFAvailable
        CloseClipboard
    Else
        Set ClipboardFormatsAvailable = Nothing
    End If
    
    Exit Property
ErrorHandler:
    On Error Resume Next
    CloseClipboard
End Property

Public Function GetClipboardText(ByVal aClipboardFormatNumber As Long) As String
'Do not handle errors - let them bubble up
    Dim wLen As Integer
    Dim hMemory As Long
    Dim hMyMemory As Long
    Dim lpMemory As Long
    Dim lpMyMemory As Long
    Dim RetVal As Variant
    Dim haveMemoryLocked As Boolean
    Dim wClipAvail As Integer
    Dim szText As String
    Dim wSize As Long
    
    
    Dim clipBoardText As String
    clipBoardText = ""
    
'Before accessing the clipboard, find out if the requested format is available
    If IsClipboardFormatAvailable(aClipboardFormatNumber) = APINULL Then
        Err.Raise vbObjectError + 1, "vbaClipboard", "Requested clipboard format number " & aClipboardFormatNumber & " is not available on the clipboard."
        Exit Function
    End If
    
    
    Dim success As Boolean
    success = OpenClipboard(0)
    If success Then
'Get a handle to a memory structure containing the clipboard data in the requested format
        hMemory = GetClipBoardData(aClipboardFormatNumber)
        CloseClipboard
'If the handle is null, something went wrong
        If hMemory = APINULL Then
'Throw an error
            Err.Raise vbObjectError + 1, "vbaClipboard", "Unable to retrieve data from the Clipboard."
        End If
'The handle is good. How much data came back?
        wSize = GlobalSize(hMemory)
'Fill our destination string with nulls
        clipBoardText = Space(wSize)
'Lock the memory
'Get a pointer to the locked memory area
        lpMemory = GlobalLock(hMemory)
        If lpMemory = APINULL Then
'CloseClipboard
            Err.Raise vbObjectError + 1, "vbaClipboard", "Unable to lock clipboard memory."
        End If
        
' Copy the locked memory into our string
        RetVal = lstrCpy(clipBoardText, lpMemory)
        
'Unlock memory
        GlobalUnlock hMemory
        
' Get rid of trailing stuff.
        clipBoardText = Trim(clipBoardText)
        GetClipboardText = TrimNull(clipBoardText)
    Else
        Err.Raise vbObjectError + 1, "vbaClipboard", "Unable to open Clipboard. Perhaps some other application is using it."
    End If
End Function

Public Sub SetClipboardText(ByVal aText As String, ByVal aClipboardFormatName As String)
    
    Dim wLen As Integer
    Dim hMemory As Long
    Dim lpMemory As Long
    Dim RetVal As Variant
    Dim memoryIsLocked As Boolean
    Dim memoryIsAllocated As Boolean
    Dim clipBoardIsOpen As Boolean
    
    memoryIsAllocated = False
    memoryIsLocked = False
    clipBoardIsOpen = False
    
    On Error GoTo ErrorHandler
    
' Get the length, including one extra for a CHR$(0) at the end.
    wLen = Len(aText) + 1
'Add a null to the end
    aText = aText & Chr$(0)
'Allocate some memory
    hMemory = GlobalAlloc(GHND, wLen + 1)
    If hMemory = APINULL Then
        Err.Raise vbObjectError + 1001, "vbaClipboard", "Unable to allocate memory."
    Else
        memoryIsAllocated = True
    End If
    
    lpMemory = GlobalLock(hMemory)
    If lpMemory = APINULL Then
'Throw an error
        Err.Raise vbObjectError + 1001, "vbaClipboard", "Unable to lock memory."
    Else
        memoryIsLocked = True
    End If
' Copy our string into the locked memory.
    RetVal = lstrCpy(lpMemory, aText)
' Don't send clipboard locked memory.
    RetVal = GlobalUnlock(hMemory)
'If the preceding throws an error, it will be handled in ErrorHandler
    memoryIsLocked = True
    If OpenClipboard(0&) = APINULL Then
        Err.Raise vbObjectError + 1, "vbaClipboard", "Unable to open Clipboard. Perhaps some other application is using it."
    Else
        clipBoardIsOpen = True
    End If
    
    
'Is the requested format one of the Windows built-in formats?
    Dim i As Integer
    Dim thisClipboardFormatNumber As Long
    thisClipboardFormatNumber = BuiltInClipboardFormatNumber(aClipboardFormatName)
    If thisClipboardFormatNumber = 0 Then
'Nope. Register the format
        On Error Resume Next
        thisClipboardFormatNumber = RegisterClipboardFormat(aClipboardFormatName)
        If Err.Number <> 0 Then
            Err.Raise vbObjectError + 1, "vbaClipboard", "Unable to register clipboard format: " & aClipboardFormatName & _
            ". Error message: " & Err.description
        End If
        
        On Error GoTo ErrorHandler
        If thisClipboardFormatNumber = 0 Then
            Err.Raise vbObjectError + 1, "vbaClipboard", "Unable to register clipboard format: " & aClipboardFormatName
        End If
    End If
    
'Empty the clipboard
    If EmptyClipboard() = APINULL Then
        Err.Raise vbObjectError + 1, "vbaClipboard", "Unable to empty the clipboard."
    End If
    
    If SetClipboardData(thisClipboardFormatNumber, hMemory) = APINULL Then
        Err.Raise vbObjectError + 1, "vbaClipboard", "Unable to set the clipboard data."
    End If
    
    CloseClipboard
    GlobalFree hMemory
    
    Exit Sub
ErrorHandler:
    Dim description As String
    description = Err.description
    On Error Resume Next
    If memoryIsLocked Then GlobalUnlock hMemory
    If memoryIsAllocated Then GlobalFree hMemory
    If clipBoardIsOpen Then CloseClipboard
    On Error GoTo 0
    Err.Raise vbObjectError + 1, "vbaClipboard", description
End Sub
Private Function TrimNull(ByVal aString As String) As String
    TrimNull = Left(aString, _
    InStr(1, aString, vbNullChar) - 1)
End Function

Private Function BuiltInClipboardFormatNumber(ByVal aClipboardFormatName As String) As Long
    Dim result As Long
    Select Case UCase(aClipboardFormatName)
    Case "CF_TEXT"
        result = 1
    Case "CF_BITMAP"
        result = 2
    Case "CF_METAFILEPICT"
        result = 3
    Case "CF_SYLK"
        result = 4
    Case "CF_DIF"
        result = 5
    Case "CF_TIFF"
        result = 6
    Case "CF_OEMTEXT"
        result = 7
    Case "CF_DIB"
        result = 8
    Case "CF_PALETTE"
        result = 9
    Case "CF_PENDATA"
        result = 10
    Case "CF_RIFF"
        result = 11
    Case "CF_WAVE"
        result = 12
    Case "CF_UNICODETEXT"
        result = 13
    Case "CF_ENHMETAFILE"
        result = 14
    Case "CF_HDROP"
        result = 15
    Case "CF_LOCALE"
        result = 16
    Case "CF_DIBV5"
        result = 17
    Case "CF_DSPBITMAP"
        result = &H82
    Case "CF_DSPENHMETAFILE"
        result = &H8E
    Case "CF_DSPMETAFILEPICT"
        result = &H83
    Case "CF_DSPTEXT"
        result = &H81
    Case "CF_GDIOBJFIRST"
        result = &H300
    Case "CF_GDIOBJLAST"
        result = &H3FF
    Case "CF_OWNERDISPLAY"
        result = &H80
    Case "CF_PRIVATEFIRST"
        result = &H200
    Case "CF_PRIVATELAST"
        result = &H2FF
    Case Else
        result = 0
    End Select
    BuiltInClipboardFormatNumber = result
End Function

Private Function BuiltInClipboardFormatName(ByVal aIndex As Integer) As String
    Dim n As String
    Select Case aIndex
    Case 1
        n = "CF_TEXT"
    Case 2
        n = "CF_BITMAP"
    Case 3
        n = "CF_METAFILEPICT"
    Case 4
        n = "CF_SYLK"
    Case 5
        n = "CF_DIF"
    Case 6
        n = "CF_TIFF"
    Case 7
        n = "CF_OEMTEXT"
    Case 8
        n = "CF_DIB"
    Case 9
        n = "CF_PALETTE"
    Case 10
        n = "CF_PENDATA"
    Case 11
        n = "CF_RIFF"
    Case 12
        n = "CF_WAVE"
    Case 13
        n = "CF_UNICODETEXT"
    Case 14
        n = "CF_ENHMETAFILE"
    Case 15
        n = "CF_HDROP"
    Case 16
        n = "CF_LOCALE"
    Case 17
        n = "CF_DIBV5"
    Case &H82
        n = "CF_DSPBITMAP"
    Case &H8E
        n = "CF_DSPENHMETAFILE"
    Case &H83
        n = "CF_DSPMETAFILEPICT"
    Case &H81
        n = "CF_DSPTEXT"
    Case &H300
        n = "CF_GDIOBJFIRST"
    Case &H3FF
        n = "CF_GDIOBJLAST"
    Case &H80
        n = "CF_OWNERDISPLAY"
    Case &H200
        n = "CF_PRIVATEFIRST"
    Case &H2FF
        n = "CF_PRIVATELAST"
    End Select
    BuiltInClipboardFormatName = n
End Function
```

Paste the following into `ZimMacros`.

```vbnet
Option Explicit

Sub CopyZimLink()
    Dim CurrentItem, Text, Subject
    Set CurrentItem = Application.ActiveWindow.CurrentItem
    Subject = Replace(Replace(CurrentItem.Subject, "[", ""), "]", "")
    Text = "[[outlook?" & CurrentItem.EntryID & "|Outlook: " & Subject & " (" & CurrentItem.SenderName & ")]]"
    ClipboardAccess.SetClipboardText Text, "CF_TEXT"
End Sub
```

Open any message in your Microsoft Outlook mail window. In the message window, right-click on empty space in the Ribbon and click "Customize Ribbon".

In the "Customize Ribbon" screen, add create a "Macros" Group under the "Message" tab, and add your Macro called "CopyZimLink" to it. Make sure you rename the button to "Copy Zim Link

![](http://i.imgur.com/iYC1BKy.png)

Test the macro by clicking your new "Copy Zim Link" button in the message view window. You should get something like this on the clipboard:

```
[[outlook?00000000625FCB550BB66A4681C750C87A2AE4F10700A8277858FC141E4DAA43C94F6989434A00037EDEB1310000806A85761AA42549B5DCCF070B9A2CBC0002299A16AE0000|Outlook: Foo Bar (Alice)]]
```

### Configure Microsoft Outlook to Allow Running Macros

Your system administrator may have configured Microsoft Outlook to ignore macros. You won't notice this until you quit Microsoft Outlook and start it again in a new session that didn't **edit** the macro you created above.

Go to File &rarr; Options &rarr; Trust Center &rarr; Trust Center Settings &rarr; Macro Settings, and make sure you've set it to "Notifications for all macros" or "Enable all macros".

![](http://i.imgur.com/O8fOMJ2.png)

## 2. Create a Zim Interwiki Link Configuration

Open or create `$APPDATA/zim/config/zim/urls.list`. (If you don't know where `$APPDATA` is, do Start &rarr; Run &rarr; `"%APPDATA%"` .) 

Add this to the file:

```
# This file is adapted from 'interwiki.conf' from the dokuwiki package

# Each URL may contain one of the placeholders {URL} or {NAME}
# {URL}  is replaced by the URL encoded representation of the wikiname
#        this is the right thing to do in most cases
# {NAME} this is replaced by the wikiname as given in the document
#        no further encoding is done
# If no placeholder is defined the urlencoded name is appended to the URL

outlook   outlookzim://
```

Restart Zim if you had it running.

## 3. Configure outlookzim: and outlook: URI Schemes

**Note: This step will require probably require some customization by you.**

Create the following a Windows Registry export file called `outlookschemes.reg`:

```ini
Windows Registry Editor Version 5.00

[HKEY_CLASSES_ROOT\outlook]
"URL Protocol"=""
@="URL:Outlook Folders"

[HKEY_CLASSES_ROOT\outlook\DefaultIcon]
@="\"C:\\Program Files (x86)\\Microsoft Office\\Office15\\1033\\OUTLLIBR.DLL\",-7511"

[HKEY_CLASSES_ROOT\outlook\shell]
@="open"

[HKEY_CLASSES_ROOT\outlook\shell\open]
@=""

[HKEY_CLASSES_ROOT\outlook\shell\open\command]
@="\"C:\\Program Files (x86)\\Microsoft Office\\Office15\\OUTLOOK.EXE\" /select \"%1\""

[HKEY_CLASSES_ROOT\outlookzim]
"URL Protocol"=""
@="URL:Outlook Folders Zim"

[HKEY_CLASSES_ROOT\outlookzim\DefaultIcon]
@="\"C:\\Program Files (x86)\\Microsoft Office\\Office15\\1033\\OUTLLIBR.DLL\",-7511"

[HKEY_CLASSES_ROOT\outlookzim\shell]
@="open"

[HKEY_CLASSES_ROOT\outlookzim\shell\open]
@=""

[HKEY_CLASSES_ROOT\outlookzim\shell\open\command]
@="wscript //NoLogo \"C:\\Work\\bin\\outlookzim.vbs\" \"%1\""
```

The `Office15` paths in the example file above are for Microsoft Office 2013. You **must** go find these files' actual paths in your installation and edit the `.reg` file accordingly.

Additionally, do you have a place you like to keep shell scripts? I keep mine in `C:/Work/bin`. If you use another folder, make a substitution here. `outlookzim.vbs` will be created in a later step.

When you `outlookschemes.reg` customized correctly, launch it. The registry entries will be imported into your Windows Registry.

## 4. Create a VBScript Shell Script

This shell script handles the fake `outlookzim:` URI scheme you created in the previous step. It finds the message's GUID from the command line arguments passed in, and then executes the correct URI in the form `outlook:GUID`, which causes Microsoft Outlook to open the message. (Remember, the intermediate script is because you can't configure Zim to open `outlook:` URIs directly; it thinks you're trying to link to a local Zim page.)

Create the a file `C:/Work/bin/outlookzim.vbs` with the following script. (Don't forget to use a different path if you wrote something different in the previous step.)

```vbnet
Dim Shell, url
Set Shell = WScript.CreateObject("WScript.Shell")
url = Replace(WScript.Arguments(0), "zim://", ":")
If(Right(url, 1) = "/") Then
	url = Left(url, Len(url) - 1)
End If
Shell.Run """C:\Program Files (x86)\Microsoft Office\Office15\OUTLOOK.EXE"" /select " & url
```

# Usage

You should be all set now. To try it out:

1. Open a message in Microsoft Outlook.
2. Click "Copy Zim Link" in the Ribbon.
3. Paste the link into a Zim page. (If you want to see the markup you pasted reformatted as normal Zim text, use the View &rarr; Reload command, or just navigate to another page and back.)
4. Close the original message window and click the link in Zim to test it.