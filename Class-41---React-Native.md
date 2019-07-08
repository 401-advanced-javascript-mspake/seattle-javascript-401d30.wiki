### Expo tools  
`npm install -g expo-cli`  
```  
expo init AwesomeProject

cd AwesomeProject
npm start # you can also use: expo start
```  
  
**Note:** 
* "Because you don't build any native code when using Expo to create a project, it's not possible to include custom native modules beyond the React Native APIs and components that are available in the Expo client app." 
* "...you'll just need to "eject" eventually to create your own native builds. If you do eject, the "Building Projects with Native Code" instructions will be required to continue working on your project."   
  
### React Native  
Sample component:  
```
import React, { Component } from 'react';
import { Text, View } from 'react-native';

export default class HelloWorldApp extends Component {
  render() {
    return (
      <View style={{ flex: 1, justifyContent: "center", alignItems: "center" }}>
        <Text>Hello, world!</Text>
      </View>
    );
  }
}
```
  
