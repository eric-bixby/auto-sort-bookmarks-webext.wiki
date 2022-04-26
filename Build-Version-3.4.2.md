## Dependencies

Click on links for install instructions:

* [NodeJS](https://nodejs.org/) LTS/12
* [weh](https://www.npmjs.com/package/weh) (currently depends on node LTS/12)
* [web-ext](https://www.npmjs.com/package/web-ext)

## Source Folder

Because the output will contain relative paths, when building, the source code folder needs to be at the same folder level as the original build (the names don't need to match, just the folder levels). 
For comparison, here's the path I extracted the source code into for version 3.4.2:

`/Users/ericbixby/temp/auto-sort-bookmarks-webext-3.4.2`

## Install web-exit

Install web-ext:
```bash
npm i -g web-ext
```

## Install gulo and weh

First, follow the instructions under the section "All Versions Setup".

Install weh:
```bash
npm i -g gulp@4.0.2
npm i -g weh@2.10.0
```

Override dependency with the same version used for the submitted source:
```bash
cd /usr/local/lib/node_modules/weh
cp /Users/ericbixby/temp/auto-sort-bookmarks-webext-3.4.2/weh-npm-shrinkwrap.json ./npm-shrinkwrap.json
npm i
```

## Build

The following script will build/generate the target Javascript code and bundle it into a .xpi file:

```bash
cd /Users/ericbixby/temp/auto-sort-bookmarks-webext-3.4.2
./build_ff.sh
```

The only difference between the submitted source and the generated source should be the "build.date" file.

_Version 3.4.2 built: Thu Apr 21 2022 19:37:20 GMT-0700 (Pacific Daylight Time)_
