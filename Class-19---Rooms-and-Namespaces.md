### Namespaces  
Can be considered endpoints or paths. Default is '/'  
Allows for separation of concerns.  
Emits a 'connection' event, receives each Socket instance.  
use .of() to create custom namespaces.  
  
### Rooms  
Sub-divisions inside a namespace.  
Sockets that are connected to a given namespace can join or leave rooms as desired.  
Emit using .to() or .in()  
