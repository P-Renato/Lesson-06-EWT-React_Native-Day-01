# Lesson-06-EWT-React_Native-Day-01

## React Native

- React Native is a framework for building (mostly) mobile apps
- You **can** use it to do web things too, but that's rare

- It uses the core logic of React
- Instead of HTML/CSS the UI is built with native components

    - Instead of `<div>` and `<span>` you have `<View>` and `<Text>`
    - Instead of `<img>` you have `<Imgage>`

- These native components are not rendered into HTML elements
- They are rendered into a native mobile user interface

- A React Native app can target Android, iOS or the web
    - You 100% can use RN to produce from the same code an
        - Android app 
        - iOS app
        - Web app

- But very often it's just one of these
- For simplicity, we will only focus on Android
    - Developing for Apple is complex...

- To properly test, we ill also need to create an Android emulator
    - This is a bit of pain, but it's necessary
    - This will also take a lot of RAM / Memory to run
    - I hope our laptops can take it!

- You have access to many native device APIs
    - Geolocation, Camera, Compass, Gyroscope...


```jsx
    // App.js in React Native project
    import {StyleSheet, Text, View } from 'react-native'


    export default function App(){

    }
```

## Expo

- We will use the expo CLI tool to help us
    - Expo isn't technically necessary, but it makes things a lot easier

- Wrapper and Toolkit built on top of React Native
    - Makes RN easier to set up
    - Provides a really cool hot update cycle
    
