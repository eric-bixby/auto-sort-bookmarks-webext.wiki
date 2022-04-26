_built: Mon Feb 24 2020 22:01:46 GMT-0800 (Pacific Standard Time)_

First, follow the instructions under the section "All Versions Setup".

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
