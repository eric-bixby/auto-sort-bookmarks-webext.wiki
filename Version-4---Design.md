For the next version, I'm going to use an alternate approach in ASB to address the current limitations.

## Limitations

* Lack of control over "Web Extensions" (Web-Ext) API.  The Web-Ext-API does not provide a locking mechanism to prevent user/system changes while ASB is sorting bookmarks.  This may cause corruption and performance issues.

* Lack of features in "Web Extensions" API that previously existed in Mozilla API.  The Web-Ext-API has removed features such as "tags" which were available in the Mozilla-API.  This caused a major breakage to the original design of ASB for the excluded-folders feature.

## Solutions

* Remove dependency on "Web Extensions" API during sorting.  Only use API to import/export of data.  Everything else should be independent of the Web-Ext-API and the browser.  If the user wishes to import the sorted bookmarks back into the browser, that's fine (it will be a single atomic operation), but there will no longer be real-time sorting of the active bookmark storage based on API events (which may be one or more uncontrolled/corruptable operations).

* Store all information as JSON in local and/or cloud storage.

* Allow data to be exported as Netscape Bookmark format.  This data can then be transferred to a cloud system if the user wishes.  However, it's important that the data remain user-owned/controlled/managed (portable) and not limited to the add-on or the browser.

* Provide a JavaScript UI as part of the add-on for managing the bookmarks (this will be completely separate from the browser's bookmark manager).  Sorting will be coordinated in real-time with UI events (UI may be locked during sorting, but sorting will be limited to only what was changed in the UI).

* UI will support drag-and-drop.

* Include "sort criteria" as tags (supported by Netscape Bookmark format).  Have a "default/global" sorting criteria, but also have a folder-level criteria option (just that folder or that folder and its children).

## Dropping This Idea

I've thought about this for a while.  I did some prototyping but not much coding.  While I think it could be done, here's why I'm dropping it:

* Requires writing an iOS app.  This means paying $100 a year for the privilege.  Not that there anything wrong with that if doing it to make money.  I'm working on this project purely for personal use (mine and others) and not to make money.  Yes, I can do android for free, but I personally use an iPhone.  Yes, I could charge a small price to offset the expense, but I cannot justify doing that for an open-source project.

(to be continued).
