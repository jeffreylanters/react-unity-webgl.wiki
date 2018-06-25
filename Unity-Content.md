When rendering an [Unity Component](https://github.com/jeffreylanters/react-unity-webgl/wiki/Unity-Component), you have to specify which Unity build to run within the context. To do so you have to create an Unity Content object. Within the object you can specify various parameters to tell the component how to render, what to render and how to handle events.

## New UnityContent

The most basic setup contains two strings, a path to the JSON source, and another one to your [Unity Loader](https://github.com/jeffreylanters/react-unity-webgl/wiki/Unity-Loader) JavaScript file. The paths are relative to the index.html file or your project so make sure you'll assign the correctly. An implementation could look something like:

```js
let unityContent = new UnityContent(
  "MyGame/Build.json",
  "MyGame/UnityLoader.js"
);
```

## Optional Config

An optional third overload can contain additional [Unity Config](https://github.com/jeffreylanters/react-unity-webgl/wiki/Unity-Config) object. An implementation could look something like:

```js
let unityContent = new UnityContent(
  "MyGame/Build.json",
  "MyGame/UnityLoader.js", {
    modules: { },
    unityVersion: UnityVersion.UNITY_2017
  }
);
```