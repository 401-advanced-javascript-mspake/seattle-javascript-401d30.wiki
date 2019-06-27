`create-react-app socket-timer`  
`import openSocket from 'socket.io-client';`  
`const socket = openSocket('http://socketServer.url');`  
Create a function to wrap the socket.io Client logic (listeners, etc...) and export it.  
Import it into the react component you want to use it in and call it in the constructor.  
`constructor(props) {   
  super(props);  
  subscribeToTimer((err, timestamp) => this.setState({  
    timestamp   
  }));  
}`  
(Code examples from: https://medium.com/dailyjs/combining-react-with-socket-io-for-real-time-goodness-d26168429a34)  
  
Conversely, you can just have it wrapped in a method on the component.  
Basically, you have logic that sets state based on receiving an emit from the server.  