When rendering a [Unity Component](https://github.com/elraccoone/react-unity-webgl/wiki/Unity-Component), you have to specify which Unity build to run within the context. To do so you have to create an Unity Content object. Within the object you can specify various parameters to tell the component how to render, what to render and how to handle events.

## Creating the Context

Creating a UnityContext object is simple, just create a new UnityContext model and pass your [UnityConfig](https://github.com/elraccoone/react-unity-webgl/wiki/Unity-Config) with it.

```js
let unityContext = new unityContext({
  loaderUrl: "build/myunityapp.loader.js",
  dataUrl: "build/myunityapp.data",
  frameworkUrl: "build/myunityapp.framework.js",
  codeUrl: "build/myunityapp.wasm"
});
```

## Adding events

You can add event system to each Unity Content object. These events can listen to events emitted by your Unity applications JSLib or by any of the [Build in events](https://github.com/elraccoone/react-unity-webgl/wiki/Built-in-events). Click [here](https://github.com/elraccoone/react-unity-webgl/wiki/Communication-Guide) to learn more about event system. An implementation could look something like:

```js
unityContent.on("GameOver", score => {
  // Do something...
});
```

## Sending messages to your Unity content

The unity content object also allows you to send messages back to your Unity player. The first paramater contains the name of the game object you want to send your message to. The seconds parameter contains the name of the **public** method attached to the game object. 

These message can contain an optional value to take full control of the two-way communication. You can read more about parameters and [JavaScript to Unityscript types here](https://github.com/elraccoone/react-unity-webgl/wiki/JavaScript-to-UnityScript-types). An implementation could look something like:

```js
unityContent.send("SpawnController", "StartGame");
unityContent.send("SpawnController", "SpawnEnemies", 100);
```

## Setting Fullscreen

The Unity content object allows you to enable and disable the fullscreen mode of your application. Cursor locking (using Cursor.lockState) and full-screen mode are both supported in WebGL, implemented using the respective HTML5 APIs (Element.requestPointerLock and Element.requestFullscreen). These are supported in Firefox and Chrome. Safari cannot currently use full-screen and cursor locking. An implementation could look something like:

```js
unityContent.setFullscreen(true);
unityContent.setFullscreen(false);
```