https://developer.mozilla.org/en-US/Add-ons/SDK/Tutorials/l10n

##HTML

data/configureFolders.html:
- data-l10n-id="Folders to Sort - Auto-Sort Bookmarks"
- data-l10n-id="Folders to Sort"
- data-l10n-id="Uncheck the folders to exclude when sorting."

data/confirmation.html:
- data-l10n-id="Do you want to enable the autosort?"
- data-l10n-id="Yes"
- data-l10n-id="No"
- data-l10n-id="Change options"

##JavaScript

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

##Preferences

[\*_label]

[\*_options.\*]

[\*_title]

lib/main.js:
- simplePrefs.on("case_insensitive", adjustSortCriteria);
- simplePrefs.on("sort_by", adjustSortCriteria);
- simplePrefs.on("then_sort_by", adjustSortCriteria);
- simplePrefs.on("folder_sort_by", adjustSortCriteria);
- simplePrefs.on("inverse", adjustSortCriteria);
- simplePrefs.on("then_inverse", adjustSortCriteria);
- simplePrefs.on("folder_inverse", adjustSortCriteria);
- simplePrefs.on("folder_sort_order", adjustSortCriteria);
- simplePrefs.on("livemark_sort_order", adjustSortCriteria);
- simplePrefs.on("smart_bookmark_sort_order", adjustSortCriteria);
- simplePrefs.on("bookmark_sort_order", adjustSortCriteria);
- simplePrefs.on("exclude_folders", showConfigureFoldersToExclude(sortIfAuto));
