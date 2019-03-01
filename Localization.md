These are notes on how/where localization is specified.

Here's a tutorial for reference:<br>
https://developer.mozilla.org/en-US/Add-ons/SDK/Tutorials/l10n

## HTML

data/configureFolders.html:
- data-l10n-id="Folders to Sort - Auto-Sort Bookmarks"
- data-l10n-id="Folders to Sort"
- data-l10n-id="Uncheck the folders to exclude when sorting."

data/confirmation.html:
- data-l10n-id="Do you want to enable the autosort?"
- data-l10n-id="Yes"
- data-l10n-id="No"
- data-l10n-id="Change options"

## JavaScript

lib/bookmarks.js:
- _("Bookmarks Menu")
- _("Bookmarks Toolbar")
- _("Unsorted Bookmarks")

lib/configure-folders.js:
- _("Recursive")
- _("The sub-folders are recursively excluded.")
- _("Loading...")

lib/main.js:
- _("sort_bookmarks")

## Miscellaneous

toolbar/tool-tip:
sort_bookmarks=Sort Bookmarks

folders:
- menu_title=Bookmarks Menu
- toolbar_title=Bookmarks Toolbar
- unsorted_title=Unsorted Bookmarks

folders:
- Bookmarks Menu=Bookmarks Menu
- Bookmarks Toolbar=Bookmarks Toolbar
- Unsorted Bookmarks=Other Bookmarks

## Preferences (inline options)

button:
- exclude_folders_title=Folders to Sort
- exclude_folders_label=Configure...

list-box:
- sort_by_title=Sort By
- then_sort_by_title=Then Sort By
- folder_sort_by_title=Sort Folder By

list-box-options:
- sort_by_options
- then_sort_by_options
- folder_sort_by_options

checkbox:
- auto_sort_title=Auto-sort
- case_insensitive_title=Case Insensitive
- inverse_title=Inverse Order
- then_inverse_title=Inverse Second Order
- folder_inverse_title=Inverse Folder Order

combo-box:
- folder_sort_order_title=Folder Sort Order
- livemark_sort_order_title=Livemark Sort Order
- smart_bookmark_sort_order_title=Smart Bookmark Sort Order
- bookmark_sort_order_title=Bookmark Sort Order
- delay_title=Delay
- folder_delay_title=Delay for Folders
