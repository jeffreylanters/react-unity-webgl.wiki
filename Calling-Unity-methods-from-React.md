Sometimes you need to send some data or notification to the Unity script from the browser’s JavaScript. The recommended way of doing it is to call methods on GameObjects in your content. To get started import the class UnityEvent from react-unity-webgl.

```js
context.send(
  gameObjectName: string, 
  methodName: String, 
  parameter?: any
): void;
```

Where objectName is the name of an object in your scene; methodName is the name of a method in the script, currently attached to that object. When you've created a new UnityEvent, you can call the 'emit' function to fire it into Unity. You can pass an optional parameter value.

```js
import React, { Component } from "react";
import Unity, { UnityContent } from "react-unity-webgl";

export default class App extends Component {

  constructor(props) {
    super(props);
    this.unityContent = new UnityContent(
      "Public/Build/myGame.json",
      "Public/Build/UnityLoader.js"
    );
  }

  componentDidMount() {
    this.unityContent.send("SpawnBehaviour", "SpawnEnemies", 1000);
    this.unityContent.send("SpawnBehaviour", "GameReady");
  }

  render() {
    return  <Unity unityContent={this.unityContent} />;
  }
}
```

While in Unity the following script is attached the a game object named 'SpawnBehaviour'.

```cs
using UnityEngine;

public class SpawnController: MonoBehaviour {

  public void SpawnEnemies (int count) {
    Debug.Log (string.Format ("Spawning {0} enemies", count));
  }

  public void GameReady () {
    Debug.Log ("Game is ready!");
  }
}
```