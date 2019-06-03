If it emits an event, it's a member of the EvenEmiter Class.  
`eventEmitter.on()` - invoked every time the specified event occurs  
`eventEmitter.once()` - invoked only once (the first time the event occurs)  
To make it async: ` setImmediate()` or `process.nextTick()`  
  
Main tenants of event driven programming:  
* "An Event Handler is a callback function that will be called when an event is triggered."  
* "A Main Loop listens for event triggers and calls the associated event handler for that event."  
  
