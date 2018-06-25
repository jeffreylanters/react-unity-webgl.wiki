When rendering an [Unity Component](https://github.com/jeffreylanters/react-unity-webgl/wiki/Unity-Component), you have to specify which Unity build to run within the context. To do so you have to create an `UnityContent` object. Within the object you can specify various parameters to tell the component how to render, what to render and how to handle events.

## New UnityContent

The most basic setup contains two strings, a path to the JSON source, and another one to your UnityLoader JavaScript file. The paths are relative to the index.html file or your project so make sure you'll assign the correctly. It could look something like:

```js
let unityContent = new UnityContent(
  "MyGame/Build.json",
  "MyGame/UnityLoader.js"
);
```