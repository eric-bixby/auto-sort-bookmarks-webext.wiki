The purpose of this post is to document the changes made to the code and to explain the thought process for design decisions.

* JavaScript Generators are slow -- TBD.

* Mozilla Bookmark Observer -- might be a bug with Mozilla, but saw several observer events for a single change.  Sorting was also triggering observer events.  This resulted in looping and increased memory usage.  Memory increase caused by cache for observer events during sorting.