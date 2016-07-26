## Installation Windows ##

This chapter describes the installation of the gtksourceview2 on Windows which is required to use the "Source View" (Codeblokken) plugin.

~~Note: gtksourceview2 is currently not available in the Windows Release 0.62 http://www.glump.net/software/zim-windows.~~ Release 0.63 for Windows includes GtkSourceView.

A workaround is to install:
   * Python
   * A PyGTK package which includes the gtksourceview2 
   * Zim full source.


Installation steps:

1. Download and install Python 2:
   * https://www.python.org/ftp/python/2.7.8/python-2.7.8.msi
2. Download and install PyGTK all in one with PyGtkSourceView2:
   * http://ftp.gnome.org/pub/GNOME/binaries/win32/pygtk/2.24/pygtk-all-in-one-2.24.2.win32-py2.7.msi
   * Important: Check PyGtkSourceView2 2.10.1 in the installation window.
3. Extract the Zim full source into C:\Program Files (x86)\zim-0.62\: 
   * http://zim-wiki.org/downloads/zim-0.62.tar.gz
4. Create a new shortcut, or start Zim from the command prompt:
   * C:\Python27\pythonw.exe "C:\Program Files (x86)\zim-0.62\zim.py"
5. Goto chapter "Source View plugin usage" below.


## Installation Linux ##
This chapter describes the gtksourceview2 installation on Linux.

1. Download and install Zim:
   * http://zim-wiki.org/downloads/zim_0.62_all.deb
2. Run in in command prompt:
   * Debian: 
    `$ sudo apt-get install python-gtksourceview2`
   * Fedora: 
    `$ sudo dnf install pygtksourceview`
2. Start Zim:
   * $ zim


## Source View plugin usage ##
1. Enable the Source View plugin:
   * Edit > Preferences > Plugins > Check: Source View > OK
   * Note: The installation was not successful when Source View is grayed out and gtksourciew2 red colored.
2. Insert a new code block:
   * Insert > Code Block
   * Set a language
   * Enter your source code
