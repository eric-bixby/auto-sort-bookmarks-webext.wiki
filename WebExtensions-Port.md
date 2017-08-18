The intent of this page is to capture my notes, design decisions, and miscellany for the task of porting the auto-sort-bookmarks add-on from using the Mozilla add-on API to the Chrome Web Extensions API.

Because Palemoon does not currently plan to switch to Web Extensions, this add-on will need to be forked.  The main fork will migrate to Web Extensions and the new fork (ASB-PM) will support Palemoon exclusively.

The "[embedded](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Embedded_WebExtensions)" feature will be used to migrate settings stored using the Mozilla API to Web Extension.  This means a minor release of the add-on will be needed that will migrate settings from the old storage location to the new location.  Otherwise, users will just need to use the default settings from the Web Extension version of the add-on.

I found a tool called '[weh](https://www.npmjs.com/package/weh)' which stands for Web Extension Helper.  It's available via NPM.  It's a tool and kind-of-framework.  This helps with creating add-ons for Firefox, Chrome, Edge, and Opera.  However, Edge doesn't support the bookmarks API so there's no point supporting Edge.

In Web-Extensions, background is the entry point.

***

- [ ] transfer data from "package.json" to "manifest.json"
- [ ] write Python script to convert preferences in "package.json" to "defaults-weh".json
- [ ] remove: const sdk = require("sdk");
- [ ] remove: exports.x = x;
- [ ] combine files into single js file.
