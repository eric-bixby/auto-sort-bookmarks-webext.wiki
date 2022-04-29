## Operating System

Built on Ubuntu 20.04.4 LTS

## Install NodeJS

Install [NodeJS version 12.22.12](https://nodejs.org/en/about/releases/) (npm version 6.14.16)

## Source Folder

Because the output will contain relative paths, when building, the source code folder needs to be at the same folder level as the original build (the names don't need to match, just the folder levels). 
For comparison, here's the path I extracted the source code into for version 3.4.2:

`/Users/ericbixby/temp/auto-sort-bookmarks-webext-3.4.2`

## Install web-ext

Install web-ext:
```bash
npm i -g web-ext
```

More information: [web-ext](https://www.npmjs.com/package/web-ext)

## Install weh

Install weh:
```bash
npm i -g gulp@4.0.2
npm i -g weh@2.10.0
```

Override dependencies with the same version used for the submitted source rather than the latest:
```bash
cd /usr/local/lib/node_modules/weh
cp /Users/ericbixby/temp/auto-sort-bookmarks-webext-3.4.2/weh-npm-shrinkwrap.json ./npm-shrinkwrap.json
npm i
```

More information: [weh](https://www.npmjs.com/package/weh) (weh depends on NodeJS 12.X; newer versions not supported)

## Build

The following script will build/generate the target Javascript code and bundle it into a .xpi file:

```bash
cd /Users/ericbixby/temp/auto-sort-bookmarks-webext-3.4.2
./build_ff.sh
```

The only difference between the submitted source and the generated source should be the "build.date" file.

_build.date: Fri Apr 29 2022 10:32:15 GMT-0700 (Pacific Daylight Time)_
