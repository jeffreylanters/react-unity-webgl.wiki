## JavaScript Example

```js
// Get started by creating a new React 
// component and importing the libraries!

import React from "react";
import Unity, { UnityContext } from "react-unity-webgl";

export class App extends React.Component {
  constructor(props) {
    super(props);

    // Next up create a new UnityContext object to 
    // initialise and define your WebGL build. The 
    // paths are relative from your index file.

    this.unityContext = new UnityContext({
      loaderUrl: "build/myunityapp.loader.js",
      dataUrl: "build/myunityapp.data",
      frameworkUrl: "build/myunityapp.framework.js",
      codeUrl: "build/myunityapp.wasm"
    });
  }

  // create a new function for our button to send a
  // message and spawn enemies in our unity game.

  onClick() {

    // this function sends a message to a game object 
    // named "SpawnController" to the public method
    // "SpawnEnemies" with a value of "10".

    this.unityContext.send(
      "SpawnController", 
      "SpawnEnemies", 
      10
    );
  }

  render() {

    // Finally render the Unity component and pass 
    // the Unity context through the props. And create
    // a button to handle the click event.

    return (
      <div>
        <button onClick={this.onClick.bind(this)}>Spawn!</button>
        <Unity unityContext={this.unityContext} />
      </div>
    );
  }
}
```