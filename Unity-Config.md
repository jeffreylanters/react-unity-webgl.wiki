When creating an [Unity Content](https://github.com/jeffreylanters/react-unity-webgl/wiki/Unity-Content) object, a third optional parameters is reserved for an Unity Config object. This object contains additional configuration for your content. An implementation could look something like:

```js
let unityContent = new UnityContent(
  "MyGame/Build.json",
  "MyGame/UnityLoader.js", {
    ...
  }
);
```

## Modules

The module object will overwrite the Unity modules. An implementation could look something like:

```js
let unityContent = new UnityContent(
  "MyGame/Build.json",
  "MyGame/UnityLoader.js", {
    modules: {
      ...
    }
  }
);
```

## Unity Version

There is a possibility that future releases of Unity need specific WebGL support. So I've give the option to pass your Unity Version so if some special treatment is needed, I exactly know which patches I should apply to your Unity project. 

Note that no implementations are currently made - but I recommend adding the option. Better safe than sorry. See the [UnityVersions.ts](https://github.com/jeffreylanters/react-unity-webgl/blob/master/source/enums/UnityVersion.ts) file to all the available options. An implementation could look something like:

```js
let unityContent = new UnityContent(
  "MyGame/Build.json",
  "MyGame/UnityLoader.js", {
    unityVersion: UnityVersion.UNITY_2017
  }
);
```

## ID

The ID is currently unused but could be used in future releases. An implementation could look something like:

```js
let unityContent = new UnityContent(
  "MyGame/Build.json",
  "MyGame/UnityLoader.js", {
    id: "MyGame"
  }
);
```