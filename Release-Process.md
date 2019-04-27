Here is the current process to release a new version of Auto-Sort Bookmarks:

### Git
 * Increment the version number in [manifest.json][1].
 * Update the [README][2] file.
 * Generate the `.xpi` file.
 * Create a tag with the new version.
`git tag -a v2.11.0`
 * Push new tag to git repo.
`git push --tags`
 * Create new release on the [release page][3] and upload XPI file.

### AMO
 * Update the description page on [AMO][4].
 * Upload the new version on [AMO][4].
 * Create new release notes on [AMO][4].

[1]: https://github.com/eric-bixby/auto-sort-bookmarks-webext/blob/master/src/manifest.json
[2]: https://github.com/eric-bixby/auto-sort-bookmarks-webext/blob/master/README.md
[3]: https://github.com/eric-bixby/auto-sort-bookmarks-webext/releases
[4]: https://addons.mozilla.org/en-us/firefox/addon/auto-sort-bookmarks/
