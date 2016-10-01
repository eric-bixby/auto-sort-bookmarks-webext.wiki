https://developer.mozilla.org/en-US/Add-ons/SDK/Tutorials/l10n

##Strings in HTML

data/configureFolders.html:
- data-l10n-id="Folders to Sort - Auto-Sort Bookmarks"
- data-l10n-id="Folders to Sort"
- data-l10n-id="Uncheck the folders to exclude when sorting."

data/confirmation.html:
- data-l10n-id="Do you want to enable the autosort?"
- data-l10n-id="Yes"
- data-l10n-id="No"
- data-l10n-id="Change options"

##Strings in JavaScript

(_ = "sdk/l10n")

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

##Strings in Preferences

[\*_title]

[\*_label]

[\*_options.\*]
