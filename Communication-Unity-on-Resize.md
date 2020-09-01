> **Removed since 8.0.0** The resize hook is no longer required since the introduction of responsive canvases.

On Resize is emitted when the Unity canvas has been scaled.

## JavaScript Example

```js
import React from "react";
import Unity, { UnityContext } from "react-unity-webgl";

export class App extends React.Component {
  constructor(props) {
    super(props);

    this.unityContext = new UnityContext({
      loaderUrl: "build/myunityapp.loader.js",
      dataUrl: "build/myunityapp.data",
      frameworkUrl: "build/myunityapp.framework.js",
      codeUrl: "build/myunityapp.wasm"
    });

    // Create a new listener for our resize Event.

    this.unityContext.on("resize", () => {

      // The canvas has been resized, we can now
      // act on this behaviour.
    });
  }

  render() {

    // Finally render the Unity component and pass 
    // the Unity context through the props. Along
    // with a loading progression text to inform
    // the user how fare the app is loaded.

    return <Unity unityContext={this.unityContext} />;
  }
}
```