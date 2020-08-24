On Progress is emitted while the Unity player is being loaded. The parameter contains the percentage from 0 to 1.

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

    // Create a new listener for our progression Event.
    // While the Unity player is loading, it will
    // constantly keep telling us the progression.

    this.unityContext.on("progress", progression => {

      // Now we can use the progression to for example
      // display it on our React app.

      this.setState({
        progression: progression
      });
    });
  }

  render() {

    // Finally render the Unity component and pass 
    // the Unity context through the props. Along
    // with a loading progression text to inform
    // the user how fare the app is loaded.

    return (
      <div>
        <div>{`Loading ${this.state.progression * 100} percent...`}</div>
        <Unity unityContext={this.unityContext} />
      </div>
    );
  }
}
```