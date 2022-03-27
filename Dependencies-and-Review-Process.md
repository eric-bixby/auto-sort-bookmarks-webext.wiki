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

Newer dependency installed:
old: React v16.12.0
new: React v16.13.1
