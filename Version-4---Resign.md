For the next version, I'm going to use an alternate approach in ASB to address current limitations.

## Limitations

* Lack of control over "Web Extensions" API.  The WebExt-API does not provide a locking mechanism to prevent user/system changes while ASB is sorting bookmarks.  This may cause corruption and performance issues.

* Lack of features in "Web Extensions" API that previously existed.  The WebExt-API has removed features such as "tags" which were available in the Mozilla-API.  This caused a major breakage to the original design of ASB.

## Solutions

* Remove dependency on "Web Extensions" API during sorting.  Only use API to import/export of data.  Everything else should be independent of the WebExt-API and the browser.  If the user wishes to import the sorted bookmarks back into the browser, that's fine (it will be a single atomic operation), but there will no longer be real-time sorting of the active bookmark storage (which are multiple uncontrolled operations).

* Store all information as JSON locally (file/memory).  This data can be transferred to a cloud system if the user wishes.  However, it's important that the data remain user-owned/controlled/managed (portable).

* Provide a JavaScript UI for managing the bookmarks (yes, this will be completely separate from the browser's bookmark manager).

* Include "sort criteria" within folder name.  Have a "default/global" sorting criteria, but have a folder-level criteria option (just that folder or that folder and it's children).  Since the WebExt-API doesn't support tags for storing the meta-data (excluded folders and sort criteria) embed this data within the folder name.  This will make the folder name look funny, but now the data is retained when doing import/export back-and-forth.  Embed the default/global sort preferences into the root folder name.

* I'm probably going to write this in C# and use the mono framework so that the app will run on multiple platforms.  Therefore, this will actually be in a new product rather than an upgrade to the existing add-on.  However, I will likely still need an add-on to help with the import/export functionality.
