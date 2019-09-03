I'm considering a resign or an alternate approach to ASB to address current limitations.

## Limitations

* Lack of control over "Web Extensions".  The WebExt-API does not provide a locking mechanism to prevent user/system changes while ASB is sorting bookmarks.  This may cause corruption and performance issues.

* Lack of features in "Web Extensions".  The WebExt-API has removed features such as "tags" which were available in the Mozilla-API.

## Solutions

* Remove dependency on "Web Extensions".  Only use API to import/export of data.  Everything else should be independent of the WebExt-API and the browser.  If the user wishes to import the sorted bookmarks back into the browser, that's fine (it will be a single atomic operation), but there will no longer be real-time sorting of the active bookmark storage (which are multiple uncontrolled operations).

* Store all information as JSON locally.  This data can be transferred to a cloud system, optionally.  It's important that the data remain user-owned/controlled/managed (portable).

* Provide a JavaScript UI for managing the bookmarks (yes, this will be completely separate from the browser's bookmark manager).

* Include "sort criteria" within JSON data.  Have a "default/global" sorting criteria, but have a folder-level criteria option (just that folder or that folder and it's children).
