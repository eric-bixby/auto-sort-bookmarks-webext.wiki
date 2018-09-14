General Information
-------------------

Auto-Sort Bookmarks use the Firefox's [Add-on SDK][3].

The current release process
---------------------------

Here is the current process to release a new version of Auto-Sort Bookmarks:

Git:
 * Increment the version number in [package.json][4].
 * Update the [README][6] file.
 * Generate the `.xpi` file with `jpm xpi` (`jpm` is the tool used to run/test/zip the add-on).
 * Create a git tag with `git tag -a v2.11.0` (with the new version of course) and `git push --tags` to add a new version in the [release page][19].
 * Create new release notes on github.

AMO:
 * Update the description page on [AMO][7].
 * Upload the new version on [AMO][8].
 * Write the new features and bug fixes on [AMO][8].

Localization
------------

This add-on is translated in French and [German][10] as well as English. You need to update the [locale files][11] so that it works in all these languages.

Tests
-----

The automated tests (`jpm test`) has some issues. Some tests fail. This is an issue that could be possibly fixed. This is partly why I wanted to [rewrite the whole add-on][12].

Design Decisions
----------------

 * First, I do not use the [places/bookmarks][13] module from the Add-on SDK because it is too slow. I wrote my own [bookmarks][14] module instead.
 * When a user has many bookmarks, it takes a lot of time to sort, so I made this choice to get a faster sorting.
 * Besides, if you want to test this case (many bookmarks), I made a script to generate thousands of bookmarks. You can create a similar script (I wrote one in Rust and the other one in Haskell, you can find them [here][15]).

Issues to fix
-------------

The [TODO][9] file contains the list of TODO items.

All issues can be found [here][2].

[1]: https://wiki.mozilla.org/WebExtensions
[2]: https://github.com/antoyo/auto-sort-bookmarks/issues
[3]: https://developer.mozilla.org/en-US/Add-ons/SDK
[4]: https://github.com/antoyo/auto-sort-bookmarks/blob/master/package.json
[6]: https://github.com/antoyo/auto-sort-bookmarks/blob/master/README.md
[7]: https://addons.mozilla.org/en-us/firefox/addon/auto-sort-bookmarks/
[8]: https://addons.mozilla.org/en-us/firefox/
[9]: https://github.com/antoyo/auto-sort-bookmarks/blob/master/TODO.md
[10]: https://github.com/antoyo/auto-sort-bookmarks/issues/3
[11]: https://github.com/antoyo/auto-sort-bookmarks/blob/master/locale
[13]: https://developer.mozilla.org/en-US/Add-ons/SDK/Low-Level_APIs/places_bookmarks
[14]: https://github.com/antoyo/auto-sort-bookmarks/blob/master/lib/bookmarks.js
[15]: http://codereview.stackexchange.com/questions/101621/netscape-bookmark-file-generator
[19]: https://github.com/antoyo/auto-sort-bookmarks/releases
[21]: https://github.com/antoyo/auto-sort-bookmarks/issues/19
[23]: https://github.com/antoyo/auto-sort-bookmarks/commit/dcccea98ad34058e63fa1d23953c924434493c6b
