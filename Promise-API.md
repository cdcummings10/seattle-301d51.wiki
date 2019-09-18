# Promise API

## Promise.all

This command lets you wait until several promises are all executed in parallel, and waits until all are done.

Promise.all takes an array of promises and returns a new promise.  

Example:
``let urls = [``
  ``'https://api.github.com/users/iliakan',``
  ``'https://api.github.com/users/remy',``
  ``'https://api.github.com/users/jeresig'``
``];``

``// map every url to the promise of the fetch``
``let requests = urls.map(url => fetch(url));``

``// Promise.all waits until all jobs are resolved``
``Promise.all(requests)``
  ``.then(responses => responses.forEach(``
    ``response => alert(`${response.url}: ${response.status}`)``
  ``));``