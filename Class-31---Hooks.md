### Hooks  
Functional only, won't work in classes.  
Reuse _stateful logic_ not state itself.  
**Rules of Hooks:**  
* Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions.
* Only call Hooks from React function components. Don’t call Hooks from regular JavaScript functions. (There is just one other valid place to call Hooks — your own custom Hooks. We’ll learn about them in a moment.)  
(from https://reactjs.org/docs/hooks-overview.html)  


**State Hook** - [stateProperty, setingFunction] = useState(initialStatePropertyValue) - returns the current state an a function to update it. Doesn't merge old an new state, creates a local state to use.   
**Effect Hook** - useEffect(callback). Runs after _every_ render (including the first). Can also return a function to help clean up after itself when the component unmounts.  
**Custom Built** - begins with 'use' and calls other hooks.  
**useReducer**  
**useContext**  