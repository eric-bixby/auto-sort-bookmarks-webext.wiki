Per the Mozilla/Firefox submission guidelines, add-ons that use transcompilers, like this one, need to be reproducible from the source code:
https://extensionworkshop.com/documentation/publish/add-on-policies/#submission-guidelines

If the source is built by the reviewer close to the date of the original build, the dependencies will likely be the same versions, so the review should pass.

However, two or more years after being approved, if the add-on is re-reviewed, then the generated build output will likely be different due to dependency version differences.

Therefore, use "npm shrinkwrap" on 'weh' to re-create the same dependency versions used.
