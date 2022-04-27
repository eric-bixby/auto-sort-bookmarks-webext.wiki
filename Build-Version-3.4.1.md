## Install NodeJS

Click on links for install instructions:
[NodeJS](https://nodejs.org/) LTS/12 (required by weh)

## Source Folder

Because the output will contain relative paths, when building, the source code folder needs to be at the same folder level as the original build (the names don't need to match, just the folder levels). 
For comparison, here's the path I extracted the source code into for version 3.4.1:

`/Users/ericbixby/temp/auto-sort-bookmarks-webext-3.4.1`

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
npm i -g weh@2.4.0
```

Override dependency with the same version used for the submitted source:
```bash
cd /usr/local/lib/node_modules/weh
npm i prop-types@15.7.2
npm i react@16.8.4
```

More details: [weh](https://www.npmjs.com/package/weh) (currently depends on node LTS/12)

## Build

The following script will build/generate the target Javascript code and bundle it into a .xpi file:

```bash
cd /Users/ericbixby/temp/auto-sort-bookmarks-webext-3.4.1
./build_ff.sh
```

The only difference between the submitted source and the generated source should be the "build.date" file.

_build date: Mon Feb 24 2020 22:01:46 GMT-0800 (Pacific Standard Time)_
