Per the Mozilla/Firefox submission guidelines, add-ons that use transcompilers, like this one, need to be reproducible from the source code:
https://extensionworkshop.com/documentation/publish/add-on-policies/#submission-guidelines

If the source is built by the reviewer close to the date of the original build, the dependencies will likely be the same versions, so the review should pass.

However, two or more years after being approved, if the add-on is re-reviewed, then the generated build output will likely be different due to dependency version differences.

Therefore, Use "npm shrinkwrap" on 'weh' to re-create the same dependency versions used.

Normally, the reviewer should be able to follow the [Build Process](https://github.com/eric-bixby/auto-sort-bookmarks-webext/wiki/Build-Process) instructions.  However, due to issues with WebPack, the build results differ based of the platform/environment differences.

Therefore, use the [Docker Process](https://github.com/eric-bixby/auto-sort-bookmarks-webext/wiki/Docker-Process) instead for consistent build results.
