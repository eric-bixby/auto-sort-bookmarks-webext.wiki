Per the Mozilla/Firefox submission guidelines, add-ons that use transcompilers, like this one, need to be reproducible from source code:
https://extensionworkshop.com/documentation/publish/add-on-policies/#submission-guidelines

When previous versions were submitted, the dependencies were the latest so the reviewer used the same versions because they were the latest at the time of review.

Two years after being approved, the add-on versions were re-reviewed, but the generated output is different due to dependency differences.

Therefore, the problem is, how do you bundle the add-on for submission so that it can be produced at a later time?

Install weh:
```bash
npm install -g weh@2.4.0 gulp
```

Install web-ext:
```bash
npm install -g web-ext
```

Override dependency with version used for submitted source:
```bash
cd /usr/local/lib/node_modules/weh
npm i prop-types@15.7.2
npm i react-is@16.12.0
npm i
```

When building, the "build" folder needs to be at the same folder level as the original build (the names don't need to match, just the levels):
`/Users/ericbixby/temp/auto-sort-bookmarks-webext-3.4.1/build`

The only difference should be the "build.date" file.
