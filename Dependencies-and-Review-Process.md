Per the Mozilla/Firefox submission guidelines, add-ons that use transcompilers, like this one, need to be reproducible from source code:
https://extensionworkshop.com/documentation/publish/add-on-policies/#submission-guidelines

When previous versions were submitted, the dependencies were the latest so the reviewer used the same versions because they were the latest at the time of review.

Two or more years after being approved, the add-on versions were re-reviewed, but the generated output is different due to dependency differences.

## Setup for All Versions

Because the output will contain relative paths, when building, the "build" folder needs to be at the same folder level as the original build (the names don't need to match, just the folder levels). 
For comparison, here's the path I extracted the source code into for version 3.4.1:

`/Users/ericbixby/temp/auto-sort-bookmarks-webext-3.4.1`

The only difference should be the "build.date" file.

Install web-ext:
```bash
npm install -g web-ext
```

## Version 3.4.1

_built: Mon Feb 24 2020 22:01:46 GMT-0800 (Pacific Standard Time)_

Install weh:
```bash
npm install -g weh@2.4.0 gulp@4.0.2
```

Override dependency with same version used for submitted source:
```bash
cd /usr/local/lib/node_modules/weh
npm i prop-types@15.7.2
npm i react-is@16.12.0
```

Now build the code:
```bash
cd /Users/ericbixby/temp/auto-sort-bookmarks-webext-3.4.1
./build_ff.sh
```

## Version 3.4

_built: Sat Apr 27 2019 11:37:48 GMT-0700 (PDT)_

Install weh:
```bash
npm install -g weh@2.3.1 gulp@4.0.1
```

Override dependency with same version used for submitted source:
```bash
cd /usr/local/lib/node_modules/weh
npm I gulp@4.0.1
npm I gulp4-run-sequence@0.3.2
npm I jquery@3.4.0
```

Now build the code:
```bash
cd /Users/ericbixby/temp/auto-sort-bookmarks-webext-3.4
./build_ff.sh
```
