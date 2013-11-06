## Theme and colors

See [[Set a dark theme and background]]

## Language

The language is controlled by the ``LANGUAGE`` environment variable. There is multiple options to set it.

* To set it system wide, edit the environment variables in: control panel / system / advanced system settings / advanced / environmental variables
* To set it just for the portable install of zim, edit the config file ``ZimDesktopWikiPortable\App\AppInfo\Launcher\ZimDesktopWikiPortable.ini``. In the section ``[Environment]`` add ``LANGUAGE=`` followed by the language code.
* Alternative you can create a ``.bat`` file and set the variable in the bat file before executing zim.

The language code to set is a two-letter abbreviation optionally followed by a region code. For example 'en' for English, 'en_US' for US English and 'en_GB' for British English. For most languages, only the two letter abbreviation is enough.

To find the abbreviation for your language refer to this list: [List_of_ISO_639-1_codes](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) (WP). Or check the "locale" folder in zim to find out the installed translations.

## Home and data paths

See the language section above on how to set en environment variable. You can set ``HOME`` to set the home folder, other paths are based on this. For more fine grained control use the parameters defined by the [freedesktop.org basedir specification](http://standards.freedesktop.org/basedir-spec/latest/) (XDG).
