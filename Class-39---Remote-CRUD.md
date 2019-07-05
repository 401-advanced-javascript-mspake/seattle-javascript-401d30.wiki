###### Notes from class too  
Async action should call the sync action (we only want to update the store once the request has completed)  
  
`export const postRequest = (url, payload) => dispatch => {}`  
//curried function, so that url and payload can be pre-applied and later dispatch will be called.  
//dispatch allows us access to the store  