### Context  
The value of _this_ at any given point in your code.  
There is a difference between scope and context. A function runs within the scope of the object it is in, the context for _this_ is still the containing object. THIS CAN CHANGE:  
* **call** - changes the context the function fires in when called using the call method obj.anyMethod.call(newContext). If the function takes in arguments, they are passed in after the new context .call(newContext, arg1, arg2, arg3)  
* **apply** - basically the same as call, but any arguments are passed in as an array .apply(newContext, [arg1, arg2, arg3])  
* **bind** - Doesn't run the function it's called on, instead it returns a bound instance of the function with a new context that can be stored and run later. Can bind an anonymous callback function to the _this_ of it's parent scope (be careful, because you then lose access to the _this_ that the function would normally reference).  
  
### Inheritance  
JavaScript has the ability to create objects and inheritance without classes and class inheritance.  
Three kinds of prototypes:  
* **Delegation / Differential Inheritance** - an object is used as the basis for another object that then gets access to it's methods. Ie: constructors, all objects having access to the prototype methods of objects. Main issue: storing state.  
* **Concatenative Inheritance / Cloning / Mixins** - Object.assign() Copies methods from one object to another without retaining a reference between the two.  
* **Functional Inheritance** - 