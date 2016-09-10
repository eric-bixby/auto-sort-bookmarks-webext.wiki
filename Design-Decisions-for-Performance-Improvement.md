The purpose of this post is to document the changes made to the code and to explain the thought process for design decisions.

* JavaScript Generators are slow:
https://strongloop.com/strongblog/how-to-generators-node-js-yield-use-cases/

* Mozilla Bookmark Observer -- might be a bug with Mozilla, but saw several observer events for a single change.  Sorting was also triggering observer events.  This resulted in looping and increased memory usage.  Memory increase caused by cache for observer events during sorting.

* Tried using Worker (WebWorker/ChromeWorker/PromiseWorker).  Not able to access chrome/Components.  Was able to perform
sorting in Worker, however, because Workers are only given a data-only copy of an object (no methods), had to perform
setIndex() in main thread anyways which still caused blocking.

* To prevent blocking, make setTimeout() calls within for-loop; this gives browser time to do UI stuff.
Like the following:
`    setTimeout((function(arg1){
        return function(){
            foo(arg1);
        };
    }(bar)), 2000);`
