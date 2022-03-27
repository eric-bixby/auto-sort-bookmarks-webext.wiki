Per the Mozilla/Firefox submission guidelines, add-ons that use transcompilers, like this one, need to be reproducible from source code:
https://extensionworkshop.com/documentation/publish/add-on-policies/#submission-guidelines

When previous versions were submitted, the dependencies were the latest so the reviewer used the same versions because they were the latest at the time of review.

Two years after being approved, the add-on versions were re-reviewed, but the generated output is different due to dependency differences.

Therefore, the problem is, how do you bundle the add-on for submission so that it can be produced at a later time?

Install weh:
`
# npm install -g weh@2.4.0 gulp
# cd /usr/local/lib/node_modules/weh
# npm install --save webpack@^4.0.0
# npm install --save popper.js@^1.14.3
# npm list -g --depth=0
`

Install web-ext:
`
# npm install -g web-ext
# cd /usr/local/lib/node_modules/web-ext
# npm i --save @types/download@8.0.1 body-parser@1.19.1 download@8.0.0 express@4.17.2 safe-compare@1.1.4
# npm list -g --depth=0
`
