Sometimes you need to send some data or notification to the Unity script from the browser’s JavaScript. The recommended way of doing it is to call methods on GameObjects in your content. To get started import the class UnityEvent from react-unity-webgl.

```js
context.send(gameObjectName: string, methodName: String, parameter?: any): void;
```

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
    this.unityContent.send("controller", "SpawnEnemies", 1000);
    this.unityContent.send("controller", "GameReady");
  }

  render() {
    return  <Unity unityContent={this.unityContent} />;
  }
}
```
