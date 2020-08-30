When rendering a [Unity Component](https://github.com/elraccoone/react-unity-webgl/wiki/Unity-Component), you have to specify which Unity build to run within the context. To do so you have to create an Unity Context object. Within the object you can specify various parameters to tell the component how to render, what to render and how to handle events.

## Creating the Context

Creating a Unity Context object is simple, just create a new UnityContext model and pass your [UnityConfig](https://github.com/elraccoone/react-unity-webgl/wiki/Unity-Config) with it.

```js
let unityContext = new UnityContext({
  loaderUrl: "build/myunityapp.loader.js",
  dataUrl: "build/myunityapp.data",
  frameworkUrl: "build/myunityapp.framework.js",
  codeUrl: "build/myunityapp.wasm"
});
```

## Adding event listeners

You can add event listeners to each Unity Context. These event listeners can be invoked by our Unity application's JSLib file located in your Plugins directory, or by any of the [Build in events](https://github.com/elraccoone/react-unity-webgl/wiki/Communication). Click [here](https://github.com/elraccoone/react-unity-webgl/wiki/Communication) to learn more about event system. An implementation could look something like:

```js
unityContext.on("GameOver", score => {
  // Do something...
});
```

## Sending messages to your Unity Context

The Unity Context object allows you to send messages back to your Unity Instance. The first paramater contains the name of the Game Object you want to send your message to. The seconds parameter contains the name of the **public** method attached to the game object in any of its components. 

These message can contain an optional value to take full control of the two-way communication. You can read more about parameters and [JavaScript to Unityscript types here](https://github.com/elraccoone/react-unity-webgl/wiki/JavaScript-to-UnityScript-types). An implementation could look something like:

```js
unityContext.send("SpawnController", "StartGame");
unityContext.send("SpawnController", "SpawnEnemies", 100);
```

## Setting Fullscreen

The Unity context object allows you to enable and disable the fullscreen mode of your application. Cursor locking (using Cursor.lockState) and full-screen mode are both supported in WebGL, implemented using the respective HTML5 APIs (Element.requestPointerLock and Element.requestFullscreen). These are supported in Firefox and Chrome. Safari cannot currently use full-screen and cursor locking. An implementation could look something like:

```js
unityContext.setFullscreen(true);
unityContext.setFullscreen(false);
```