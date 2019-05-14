### Node  
  
"As an asynchronous event driven JavaScript runtime" - [About Node.js](https://nodejs.org/en/about/)  
Used to run JavaScript in a system's command line.  
Built in functionality accessed through the module system, using require.  
File System Module - 'fs' used for interacting with files and directories.  
HTTP Module - used for creating http servers and making http requests.  
Streams - can have writable and readable streams. Response and request are each both, depending on if it's the server or client that's doing the reading/writing. Reading is akin to event handling.  
File server - treats files as HTTP resources.  
  
### E6   
  
* **Arrow functions and let keyword; Block scopes**  
Use different forms of variable declaration (var vs let or const) for different scope levels.  
* **Classes and inheritance; Default parameters**  
There are new keywords: class, constructor, extends, super, get. 
You can set a default value when you declare a parameter.  
* **Destructured assignment**   
Destructuring can be used on objects and arrays. You can access object properties and assign them a new name at the same time (originalKey:newName)  
* **Generators; Iterators; Maps**   
Generators us function* and yield together to create custom iterators.  For..of, usable on iterables. Map stores 2 element arrays that are key/value pairs, as such they can use things other than strings as keys.   
* **Promises; Rest parameters; Sets**  
Promises aid in the ability to have asynchronous programming. Not quite sure how to articulate rest parameters, but they're really cool. Sets contain all the same data type and no repetition.    
* **Spread operator; Template Literals**  
Spread operator(...) is a part of how rest parameters work. Template literals allow you to easily insert values into a string using the \`string ${instertedValue}\` syntax.  
  
### TDD  
  
Test driven development is an approach to software development that focuses on writing tests before you write the code. The TDD cycle is: red (write the test, it starts out as failing), green (write the code to pass the test), refactor (tidy and improve the code you've written).  
The author lists three key reasons for test driven development:  
1. It forces one to think.  
2. It makes debugging easier.  
3. It makes coding more fun. (totally agree)  
  
