### Async  
"two crucial moments in time: the moment you start the call, and the moment when you receive an answer (or a timeout)."  
**Actions**  
* Indicate request started - i.e: toggling `isFetching` flag in the state.  
* Indicate successful completion - toggling `isFetching` back again.  
* Indicate failure - toggling `isFetching` and possibly showing an error message.  
  
### Redux Thunk Middleware  
`redux-thunk`  
An action creator can return a function instead of an action object and thus becomes a thunk  
-Receives the store's dispatch method which dispatches regular synchronous actions after the async has completed.  
Middleware sits between an action being dispatched and the action being received by the reducers.  
  
### React Suspense  
"defer rendering part of your application tree until some condition is met"  
`createFetcher`  
`import { createResource } from 'simple-cache-provider';`  
