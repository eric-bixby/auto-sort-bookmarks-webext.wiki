Per the Mozilla/Firefox submission guidelines, add-ons that use transcompilers, like this one, need to be reproducible from the source code:
https://extensionworkshop.com/documentation/publish/add-on-policies/#submission-guidelines

When previous versions were submitted, the dependencies were the latest so the reviewer used the same versions because they were the latest at the time of review.

Two or more years after being approved, the add-on versions were re-reviewed, but the generated output is different due to dependency differences.

Therefore, this documents the steps needed to re-create a particular version for the review process at a later date.

## All Versions Setup

Because the output will contain relative paths, when building, the "build" folder needs to be at the same folder level as the original build (the names don't need to match, just the folder levels). 
For comparison, here's the path I extracted the source code into for version 3.4.1:

`/Users/ericbixby/temp/auto-sort-bookmarks-webext-3.4.1`

The only difference should be the "build.date" file.

Install web-ext:
```bash
npm i -g web-ext
```

## Version 3.4.2

_built: ?_
Install weh:
```bash
npm i -g gulp@4.0.2
npm i -g weh@2.10.0
```

Override dependency with the same version used for the submitted source:
```bash
cd /usr/local/lib/node_modules/gulp
cp <download_folder>/npm-shrinkwrap.json ./npm-shrinkwrap.json
npm i
cd /usr/local/lib/node_modules/weh
cp <download_folder>/npm-shrinkwrap.json ./npm-shrinkwrap.json
npm i
```

Now build the code:
```bash
cd /Users/ericbixby/temp/auto-sort-bookmarks-webext-3.4.2
./build_ff.sh
```

## Version 3.4.1

_built: Mon Feb 24 2020 22:01:46 GMT-0800 (Pacific Standard Time)_

Install weh:
```bash
npm i -g gulp@4.0.2
npm i -g weh@2.4.0
```

Override dependency with the same version used for the submitted source:
```bash
cd /usr/local/lib/node_modules/weh
npm i prop-types@15.7.2
npm i react@16.8.4
```

Now build the code:
```bash
cd /Users/ericbixby/temp/auto-sort-bookmarks-webext-3.4.1
./build_ff.sh
```

## Version 3.4

_built: Sat Apr 27 2019 11:37:48 GMT-0700 (PDT)_

Reference for workarounds used:
1) [gulp-hastask-is-not-a-function](https://stackoverflow.com/questions/48513573/gulp-error-gulp-hastask-is-not-a-function) => install gulp@3.9.1
2) [referenceerror-primordials-is-not-defined-in-node-js](https://stackoverflow.com/questions/55921442/how-to-fix-referenceerror-primordials-is-not-defined-in-node-js) => install graceful-fs@4.2.2

Install weh:
```bash
npm i -g gulp@3.9.1
npm i -g weh@2.3.1
```

Override dependency with the same version used for the submitted source:
```bash
cd /usr/local/lib/node_modules/weh
npm i gulp@3.9.1
npm I graceful-fs@4.2.2
```

**TBD: This needs more work; there are additional version changes.**

Now build the code:
```bash
cd /Users/ericbixby/temp/auto-sort-bookmarks-webext-3.4
./build_ff.sh
```
