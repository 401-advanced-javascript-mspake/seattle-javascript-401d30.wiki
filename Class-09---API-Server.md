`router.param(name, callback) - It accepts two parameters and must return a middleware. Standard implementation -> name is the name of the parameter you are looking to access and the callback has the function signature of (res, req, next, val).  
* Only accepts one parameter, not an array.  
* Only called once in a req/res cycle, even if matched by more than one thing.  
  
### Middleware  
**document middleware** - `this` refers to the document.  
**model middleware** - `this` refers to the model.  
**aggregate middleware** - `this` refers to the aggregation object.  
**query middleware** - `this` refers to the query.  
All types support pre and post hooks.  