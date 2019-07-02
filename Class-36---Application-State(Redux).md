### Redux  
(also includes notes from class)  
"Redux is a predictable state container for JavaScript apps."  
State Manager/state management system  
Holds info in “store” - components use connect  
State comes as props – the store responds to a connect with props  
Reducers are the only thing allowed to create/manipulate state inside the store – needs an ‘action’  
Actions define state changes - action is an object with two properties → type: <string>, payload: <anything, (optional)>  
Reducer – function with two arguments (initialState, action), returns new state. Held in the store. (when an action is sent to the store, it calls all the reducers. Important to have a default case in every reducer. Default, return state)  
Store is not state, it contains the state. Store does not connect to dom or virtual dom, requires a provider component to do that. No direct access to store, must be accessed indirectly. Contains the reducers as well.
Provider connects the store to the dom  
Dispatch function – allows you to send actions to the store  
Connect function – allows the component to connect to the store  
Dispatch an Action --------- > middleware --------- > Store Update  
Redux middleware – curried function, different parameters (store)(next)(action). Like any middleware, it happens between the dispatch and the state update. If you want to log something happening to state, you have to manually procede (const result = next(action)) and store the results, then do any work, then return the result back to the dispatch  
Payload – any data/anything that the action uses to do it’s thing.  
  
### Testing  
    "enzyme": "^2.7.0",  
    "jest": "^18.1.0",  
    "react-addons-test-utils": "^15.4.1",  
    "react-test-renderer": "^15.4.1",  
    "redux-mock-store": "^1.2.1",  
  
ActionCreators(calculatorActions.spec.js)  
Reducers(calculatorReducers.spec.js) - (the reducer is a pure function that takes the previous state and an action, and returns the next state.)  
