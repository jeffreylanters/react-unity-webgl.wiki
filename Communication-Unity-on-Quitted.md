On Progress is emitted while the Unity player is quitted.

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

    // Create a new listener for our on loaded Event.
    // When the unity player is quitted and unloaded,
    // the event will fire.

    this.unityContext.on("quitted", () => {

      // Now we can for example go back to another page

    });
  }

  render() {
    return (
      <div>
        <Unity unityContext={this.unityContext} />
      </div>
    );
  }
}
```