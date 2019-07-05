###### Notes from class too  
  
Async action should call the sync action (we only want to update the store once the request has completed)  
  
```
//Sync
export const post = payload => ({
     type: 'POST',  
     payload,
})
```
  
```
//Async  
export const postRequest = (url, payload) => dispatch => {  
     return superagent.post(url).send(payload)  
     .then(response => {
        dispatch(post(response.body));
      })  
     .catch(console.error)}
```  
 ---------------------------------
```  
class Record extends React.Component {
componentDidMount() {
  //in here only happens when the component mounts to the dom
}
handleSubmit = form => {
  const API_URL = .....
  this.props.handlePost(API_URL, form.formData)
}
}
```
   
```  
//returns an object, we assign the property names and assign them functions that returns a dispatch(action)  
const mapDispatchToProps = dispatch => ({
     handlePost: (url, payload) => dispatch(postRequest(url, payload)),
})
```   
  
```  
export default connect(mapStoreToProps, mapDispatchToProps)(ComponentName);
```  
  
Curried function, so that url and payload can be pre-applied and later dispatch will be called.  
Dispatch allows us access to the store  
  
