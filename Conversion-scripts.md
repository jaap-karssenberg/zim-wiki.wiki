# Import data from other formats into Zim

**_Always keep a backup of the original data and check the conversion went OK when using one of these scripts_**

* [[Microsoft OneNote Import Script]]
* [[MoinMoin Import Script]]
* [[Newton Import Script]]
* [[Notecase Import Script]]
* [Simplenote Import Script](https://github.com/bruvellu/simplenote-to-zim)
* [[Softnote Import Script]]
* [[Tomboy Import Script]] (This works for Gnote Import)

Converting from other formats to ZimWiki can also be performed from a larger number of formats using `pandoc`, for example:
* From Latex: `pandoc input.tex --from=latex --to=ZimWiki --standalone --output=output.txt`
* From Markdown: `pandoc -f markdown -t zimwiki -o output.txt -s input.md`

See https://pandoc.org/ for more formats and documentation.

# Convert ZimWiki to other formats

* ZimWiki to VimWiki. This includes full functionality of zim tasks to taskwarrior, and vimwiki taskwarrior: 
[zim2vim](https://github.com/BehindTheBrain/wiki-template/blob/master/vimwiki/zim2vim.py)