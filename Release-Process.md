Here is the current process to release a new version of Auto-Sort Bookmarks:

Git:
 * Increment the version number in [manifest.json][4].
 * Update the [README][6] file.
 * Generate the `.xpi` file with `jpm xpi` (`jpm` is the tool used to run/test/zip the add-on).
 * Create a git tag with `git tag -a v2.11.0` (with the new version of course) and `git push --tags` to add a new version in the [release page][19].
 * Create new release notes on github.

AMO:
 * Update the description page on [AMO][7].
 * Upload the new version on [AMO][8].
 * Write the new features and bug fixes on [AMO][8].

[4]: https://github.com/eric-bixby/auto-sort-bookmarks-webext/blob/master/src/manifest.json
[6]: https://github.com/eric-bixby/auto-sort-bookmarks-webext/blob/master/README.md
[7]: https://addons.mozilla.org/en-us/firefox/addon/auto-sort-bookmarks/
[8]: https://addons.mozilla.org/en-us/firefox/
[19]: https://github.com/eric-bixby/auto-sort-bookmarks-webext/releases
