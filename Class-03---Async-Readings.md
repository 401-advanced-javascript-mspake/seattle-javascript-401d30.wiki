### Asynchronicity  
  
With synchronous processes everything happens in order, one at a time. With asynch, you can run multiple things separately using the event loop/task queue.

### Promises  
  
 `new Promise( function (resolve, reject) )`  
Represent the expectation of a future value, allow it to be time independent if needed. Immutable once resolved.  
Thenable duck typing: useful but potentially hazardous. `Promise.resolve( )` can be used to normalize.   