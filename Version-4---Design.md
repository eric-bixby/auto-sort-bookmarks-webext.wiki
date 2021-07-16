For the next version, I'm going to use an alternate approach in ASB to address the current limitations.

## Limitations

* Lack of control over "Web Extensions" (Web-Ext) API.  The Web-Ext-API does not provide a locking mechanism to prevent user/system changes while ASB is sorting bookmarks.  This may cause corruption and performance issues.

* Lack of features in "Web Extensions" API that previously existed in Mozilla API.  The Web-Ext-API has removed features such as "tags" which were available in the Mozilla-API.  This caused a major breakage to the original design of ASB for the excluded-folders feature.

## Solutions

* Remove dependency on "Web Extensions" API during sorting.  Only use API to import/export data.  Everything else should be independent of the Web-Ext-API and the browser.  If the user wishes to import the sorted bookmarks back into the browser, that's fine (it will be a single atomic operation), but there will no longer be real-time sorting of the active bookmark storage based on API events (which may be one or more uncontrolled/corruptable operations).

* Store all information as JSON in local and/or cloud storage.

* Allow data to be exported in Netscape Bookmark format.  This data can then be transferred to a cloud system if the user wishes.  However, it's important that the data remain user-owned/controlled/managed (portable) and not limited to the add-on or the browser.

* Provide a JavaScript UI as part of the add-on for managing the bookmarks (this will be completely separate from the browser's bookmark manager).  Sorting will be coordinated in real-time with UI events (UI may be locked during sorting, but sorting will be limited to only what was changed in the UI).

* UI will support drag-and-drop.

* Include "sort criteria" as tags (supported by Netscape Bookmark format).  Have a "default/global" sorting criteria and a folder-level criteria option (just that folder or that folder and its children).

## Alternative

I've thought about this for a while.  I did some prototyping but not much coding.  I'm going to explain what I wanted to accomplish, why I decided to drop it, and my alternative.

Mainly, I wanted to be able to manage bookmarks on multiple platforms from anywhere (work, home, mobile).

One issue was creating an iOS app.  This means paying $100 a year for the privilege.  Not that there's anything wrong with that if doing it to make money.  I'm working on this project purely for personal use (mine and others) and not to make money so it shouldn't cost me anything other than time.  Yes, I can do android for free, but I personally use an iPhone.  Yes, I could charge a small price to offset the expense, but I cannot justify doing that for an open-source project.

The second issue was having a web host or cloud service.  This costs money also.  There are free sites but they tend to be blocked by my work proxy.  Even a $5/month plan would be an added expense and possibly blocked by my work proxy.

The third issue is that using multiple bookmark sync services doesn't work.  There will eventually be data corruption (from the movie Highlander, "there can only be one").

Here's what I decided to do instead.  Use only one sync service which means using only one web browser, so I'm using Firefox.  This works for my home and phone usage.  However, only a locked-down version of Firefox ESR is available for work, which means I cannot install add-ons and Firefox Sync is disabled (it's lame).  This means I'll have to use a virtualized copy of Firefox at work or switch everything to Chrome (which my work doesn't currently limit).

By using Firefox on my iPhone, I'm able to keep my bookmarks in sync with my desktop/laptop devices and manage them using a mobile-friendly UI.  Using a website to manage bookmarks is not easy on a mobile device unless it has been designed to be.  I'd rather use the bookmark manager built into Firefox than a website like Everysync (it's fine on a desktop/laptop but not on a phone).

## Update for Work

My preference is to use Chrome at work.  While having two sync services is not ideal it might work if I only use one at a time.  On my home Firefox (Mac). I will temporarily disable Firefox Sync of bookmarks, then use EverSync manually.