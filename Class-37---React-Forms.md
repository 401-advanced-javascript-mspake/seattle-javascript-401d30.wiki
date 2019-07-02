### Controlled Component vs. Uncontrolled Component  
  
**Controlled** - The data does not get stored in the DOM, it gets stored in the container component. The form elements are 'dumb' components, held in a container that holds the state and update/change methods. Data gets passed back and forth via callbacks/props.  
**Uncontrolled** - The data does get stored in the DOM, not the component, form element components maintain their own state.  
