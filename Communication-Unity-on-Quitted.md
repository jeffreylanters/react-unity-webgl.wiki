## JavaScript Example

```js
// Get started by creating a new React 
// component and importing the libraries!

import React from "react";
import Unity, { UnityContent } from "react-unity-webgl";

export class App extends React.Component {
  constructor(props) {
    super(props);

    // Next up create a new Unity Content object to 
    // initialise and define your WebGL build. The 
    // paths are relative from your index file.

    this.unityContent = new UnityContent(
      "MyGame/Build.json",
      "MyGame/UnityLoader.js"
    );

    // Create a new listener for our on loaded Event.
    // When the unity player is quitted and unloaded,
    // the event will fire.

    this.unityContent.on("quitted", () => {

      // Now we can for example go back to another page

    });
  }

  render() {

    // Finally render the Unity component and pass 
    // the Unity content through the props.

    return (
      <div>
        <Unity unityContent={this.unityContent} />
      </div>
    );
  }
}
```