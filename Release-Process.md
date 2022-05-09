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
 * Upload the new version on [AMO][4].
 * Update the description page on [AMO][5].

[1]: https://github.com/eric-bixby/auto-sort-bookmarks-webext/blob/master/src/manifest.json
[2]: https://github.com/eric-bixby/auto-sort-bookmarks-webext/blob/master/README.md
[3]: https://github.com/eric-bixby/auto-sort-bookmarks-webext/releases
[4]: https://addons.mozilla.org/en-US/developers/addon/auto-sort-bookmarks/versions
[5]: https://addons.mozilla.org/en-US/developers/addon/auto-sort-bookmarks/edit
