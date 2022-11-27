The permissions are defined in the [manifest.json](https://github.com/eric-bixby/auto-sort-bookmarks-webext/blob/master/src/manifest.json) file.  Each permission name corresponds to an API of the same name.  Each link in the table below will bring you to the corresponding API documentation.

| Permission/API | Usage | TODO |
| -------------- | ----- | ---- |
| [bookmarks](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/bookmarks)| Retrieve existing bookmarks and organize bookmarks | no change |
| [downloads](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/downloads) | ~~Download exported translation file~~ | remove |
| [history](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/history) | Sort bookmarks based on the time/date of last visit or visit count | make optional |
| [storage](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/storage) | Store perferences/settings in local.storage | remove |
| [tabs](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/tabs) | Open a tab for Settings and Configure Folders pages | keep, but use single tab |
