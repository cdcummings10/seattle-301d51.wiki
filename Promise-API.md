# Promise API

## Promise.all

This command lets you wait until several promises are all executed in parallel, and waits until all are done.

Promise.all takes an array of promises and returns a new promise.  If a single promise is rejected, the whole promise is rejected.

Example: [Link](https://javascript.info/promise-api#promise-all)

## Promise.allSettled

Promise.allSettled waits for all promises to settle. Even if one promise is rejected, it still executes all promises and returns after all are settled.

Example: [Link](https://javascript.info/promise-api#promise-allsettled)

## Promise.race

Similar to Promise.all but ends once the first promise is resolved. Whoever "wins the race" is returned.

Example: [https://javascript.info/promise-api#promise-race](Link)

## Promise.resolve/reject
(these methods are out of date because they are replaced in modern code by "async/await")

These functions created promises with either a resolve or reject value.

Example: [Link](https://javascript.info/promise-api#promise-resolve-reject)