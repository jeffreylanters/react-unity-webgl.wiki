- [Sending messages from React to Unity](https://github.com/jeffreylanters/react-unity-webgl/wiki/Communication-React-to-Unity)
- [Sending messages from Unity to React](https://github.com/jeffreylanters/react-unity-webgl/wiki/Communication-Unity-to-React)

# Sending Messages from React to Unity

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
  }

  // create a new function for our button to send a
  // message and spawn enemies in our unity game.

  onClick() {

    // this function sends a message to a game object 
    // named "SpawnController" to the public method
    // "SpawnEnemies" with a value of "10".

    this.unityContent.sendMessage(
      "SpawnController", 
      "SpawnEnemies", 
      10
    );
  }

  render() {

    // Finally render the Unity component and pass 
    // the Unity content through the props. And create
    // a button to handle the click event.

    return (
      <div>
        <button onClick={this.onClick.bind(this)}>Spawn!</button>
        <Unity unityContent={this.unityContent} />
      </div>
    );
  }
}
```

<br/><br/><br/>

# Sending Messages from Unity to React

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

    // Create a new listener for our Unity Events.
    // We're going to call this event "GameOver" and
    // pass the score to the listener. The second
    // parameter will be a function.

    this.unityContent.on("GameOver", score => {

      // Now we can use the score to for example
      // display it on our React app.

      this.setState({
        gameOver: true,
        score: score
      });
    });
  }

  render() {

    // Finally render the Unity component and pass 
    // the Unity content through the props.

    return <Unity unityContent={this.unityContent} />;
  }
}
```