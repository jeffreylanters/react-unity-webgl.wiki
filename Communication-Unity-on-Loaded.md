On Progress is emitted when the Unity player is loaded.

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
    // When the unity player is loaded, the event will
    // fire.

    this.unityContext.on("loaded", () => {

      // Now we can for example hide the loading overlay.

      this.setState({
        isLoading: false
      });
    });
  }

  render() {

    // Finally render the Unity component and pass 
    // the Unity context through the props. Along with
    // a text that shows wether the player is loading.

    return (
      <div>
        {this.state.isLoading === true && <div>{"Loading..."}</div>}
        <Unity unityContext={this.unityContext} />
      </div>
    );
  }
}
```