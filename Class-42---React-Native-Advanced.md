### Deployment  
You need dev accounts for the platforms you want to release on.  
Icons  
Splash screen  
Development and Production certificates.  
Basic offline support
Thorough testing  
  
### Updating  
Over-the-Air (OTA) - Patch, bugfix, minor improvement  
App Store - Major or minor version change  

    
### Platform Specific Code  
Platform module.  
Platform-specific file extensions.  
```
import {Platform, StyleSheet} from 'react-native';

const styles = StyleSheet.create({
  height: Platform.OS === 'ios' ? 200 : 100,
});
```
Can use like a switch statement  
```
import {Platform, StyleSheet} from 'react-native';

const styles = StyleSheet.create({
  container: {
    flex: 1,
    ...Platform.select({
      ios: {
        backgroundColor: 'red',
      },
      android: {
        backgroundColor: 'blue',
      },
    }),
  },
});
```
You can separate it out into different files if there's enough difference for that to make sense.  
```
BigButton.ios.js
BigButton.android.js

import BigButton from './BigButton';
```
You also have to consider the platform version.  