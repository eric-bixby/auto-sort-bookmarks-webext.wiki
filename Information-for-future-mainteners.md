General Information
-------------------

Auto-Sort Bookmarks use the Firefox's [Add-on SDK][3].

The [main.js][9] file contains many TODO. You may remove many of them. Many of them are thinks to keep in mind or ideas.

The current release process
---------------------------

Here is the current process I use to release a new version of Auto-Sort Bookmarks (feel free to change it if you don't like it).

 * Increment the version number in [package.json][4].
 * ~~Add the new features and bug fixes in [History.md][5] (Markdown format).~~
 * Update the [README][6] and the description page on [AMO][7] (I used to write the description both in French and in English, but you could delete the French version if you don't speak french).
 * Generate the `.xpi` file with `jpm xpi` (`jpm` is the tool used to run/test/zip the add-on).
 * Upload the new version on [AMO][8].
 * Write the new features and bug fixes (again) in the appropriate field on [AMO][8].
 * Create a git tag with `git tag -a v2.11.0` (with the new version of course) and `git push --tags` to add a new version in the [release page][19].

Localization
------------

This add-on is translated in french and [german][10] as well as english. You need to update the [locale files][11] so that it works in all these languages.

Tests
-----

The automated tests (`jpm test`) has some issues. Some tests fail. This is an issue that could be possibly fixed. This is partly why I wanted to [rewrite the whole add-on][12].
Around 571 out of 591 tests passed as of October 13, 2015 with Firefox 41.

Design Desicions
----------------

 * First, I do not use the [places/bookmarks][13] module from the Add-on SDK because it is too slow. I wrote my own [bookmarks][14] module instead.
 * When a user has many bookmarks, it takes a lot of time to sort, so I made this choice to get a faster sorting.
 * Besides, if you want to test this case (many bookmarks), I made a script to generate thousands of bookmarks. You can create a similar script (I wrote one in Rust and the other one in Haskell, you can find them [here][15]).
 * Second, a created a [Thread][16] class and I use it with generators to avoid freezing Firefox while sorting (if this is long, it is not great). It is not really in parallel, but it does a `setTimeout` to allow Firefox to update its UI before continue sorting. The generators are thus used to "pause" the sorting at any time.

Most important issues to fix
----------------------------

 * High CPU usage ([issue #19][21]).

All issues can be found [here][2].

You will also need to remove the "Looking for contributors" page (revert this [commit][23]).

Whole Rewrite
-------------

I think a rewrite of the add-on should be benificial (mostly because the way I coded it to avoid blocking Firefox while sorting seems bad).

Perhaps it will be better to wait for [e10s][22] and [WebExtensions][1] before rewriting Auto-Sort Bookmarks.

Palemoon version
----------------

 * I made a [palemoon branch][17] to keep a version compatible with Palemoon.
 * If you want to support this Firefox fork, you can find a version working with Palemoon in this branch.
 * I tried to add it of the [Palemoon add-ons website][18] but I have not found how to do it.
 * I contacted someone by PM on their forum, but I have not got a response. You could no doubt found more details by posting on their forum.
 * The Palemoon version still use the old [`cfx`][20] tool.

If you have any questions, feel free to ask.

[1]: https://wiki.mozilla.org/WebExtensions
[2]: https://github.com/antoyo/auto-sort-bookmarks/issues
[3]: https://developer.mozilla.org/en-US/Add-ons/SDK
[4]: https://github.com/antoyo/auto-sort-bookmarks/blob/master/package.json
[5]: https://github.com/antoyo/auto-sort-bookmarks/blob/master/History.md
[6]: https://github.com/antoyo/auto-sort-bookmarks/blob/master/README.md
[7]: https://addons.mozilla.org/en-us/firefox/addon/auto-sort-bookmarks/
[8]: https://addons.mozilla.org/en-us/firefox/
[9]: https://github.com/antoyo/auto-sort-bookmarks/blob/master/lib/main.js
[10]: https://github.com/antoyo/auto-sort-bookmarks/issues/3
[11]: https://github.com/antoyo/auto-sort-bookmarks/blob/master/locale
[12]: #user-content-whole-rewrite
[13]: https://developer.mozilla.org/en-US/Add-ons/SDK/Low-Level_APIs/places_bookmarks
[14]: https://github.com/antoyo/auto-sort-bookmarks/blob/master/lib/bookmarks.js
[15]: http://codereview.stackexchange.com/questions/101621/netscape-bookmark-file-generator
[16]: https://github.com/antoyo/auto-sort-bookmarks/blob/master/lib/thread.js
[17]: https://github.com/antoyo/auto-sort-bookmarks/tree/palemoon
[18]: https://addons.palemoon.org/extensions/all-extensions/
[19]: https://github.com/antoyo/auto-sort-bookmarks/releases
[20]: https://developer.mozilla.org/en-US/Add-ons/SDK/Tools/cfx
[21]: https://github.com/antoyo/auto-sort-bookmarks/issues/19
[22]: https://wiki.mozilla.org/E10s
[23]: https://github.com/antoyo/auto-sort-bookmarks/commit/dcccea98ad34058e63fa1d23953c924434493c6b