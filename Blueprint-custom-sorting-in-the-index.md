See mailing list thread for request for comments and discussion: https://lists.launchpad.net/zim-wiki/msg03267.html

## Comments

* Yes, we want custom sorting
  * Use case 1: data is sorted in nature, e.g. chapters in a book, slides in a PPT
  * Use case 2: Efficiency and "spatial memory", put most often used pages in a prominent place and find them back where you put them
* Better search integration could be an alternative for use case 2 - but not a mutually-exclusive alternative
* Switching between sorted / alphabetically makes sense, in addition think about sorting by creation time and modification time + suggestion to allow plugins to alter the sorting
* Main index would switch view by context menu
* New pages on top or bottom: most favor bottom, no strong driver from use case
* Would make sense to have a view where some pages are "pinned" on the top of the index, remainder sorted alphabetically

## Requirements

* Store custom sorting in notebook per section
* Track custom sorting in index in addition to alphabetical sequence and creation & modification times
* Allow different views of the same structure with different sorting
* Allow plugins to set the custom sorting
* Allow the user to choose the view per section, non-recursive
* When in custom sorting mode, allow order to be changed by key bindings and drag-n-drop
* When not in custom sorting mode, warn user on attempt to change order

## Design

* In the interface need to distinguish between the view of the data and the sorting mode
  * Switching view does not change sorting, switching sorting does
  * Warn user before resetting manual sort order
* Decide which widget does what
  * E.g. for pages "pinned" on top, use a separate widget with favorites?
  * Should index pane offer all views, or just one sorting ?
    * Alternative views could be implemented as separate widgets - e.g. email reader style pane - in that case sorting "view" is taken care of by clicking the column headers
