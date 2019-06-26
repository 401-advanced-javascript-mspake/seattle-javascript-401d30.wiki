### Context API  
Pass data without having to pass props through every level from point a to point b. Subscribe directly to the context you create.  
Useful when many components need access to the same data, or if the data has a long distance to travel through the app structure.  
Can have multiple instances of context (separation of concerns)  
**Careful** - It can make components less reusable, choose it's usecases carefully.  
- Consider component composition. (You can pass a component down instead of props).  
  
#### API Methods  
React.createContext  
Context.Provider  
Class.contextType  
Context.Consumer  
 
