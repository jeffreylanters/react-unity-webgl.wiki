When creating a [UnityContext](https://github.com/elraccoone/react-unity-webgl/wiki/Unity-Context) object, a UnityConfig should be passing along. This object contain configuration for Unity to start your application your content. A minimal implementation should look something like:

```js
let unityContext = new UnityContext({
  loaderUrl: "build/myunityapp.loader.js",
  dataUrl: "build/myunityapp.data",
  frameworkUrl: "build/myunityapp.framework.js",
  codeUrl: "build/myunityapp.wasm"
});
```

## Modules

The module object will overwrite the Unity modules. An implementation should look something like:

```js
let unityContext = new UnityContext({
  loaderUrl: "build/myunityapp.loader.js",
  dataUrl: "build/myunityapp.data",
  frameworkUrl: "build/myunityapp.framework.js",
  codeUrl: "build/myunityapp.wasm",
  module: { /* ... */ }
});
```

## Streaming Assets URL

The streaming assets url defines a the location for the assets to be streamed from. An implementation should look something like:

```js
let unityContext = new UnityContext({
  loaderUrl: "build/myunityapp.loader.js",
  dataUrl: "build/myunityapp.data",
  frameworkUrl: "build/myunityapp.framework.js",
  codeUrl: "build/myunityapp.wasm",
  streamingAssetsUrl: "build/streamingAssets/"
});
```

## Meta Company Name

The company name could be set for the application to use. An implementation should look something like:

```js
let unityContext = new UnityContext({
  loaderUrl: "build/myunityapp.loader.js",
  dataUrl: "build/myunityapp.data",
  frameworkUrl: "build/myunityapp.framework.js",
  codeUrl: "build/myunityapp.wasm",
  companyName: "El Raccoone"
});
```

## Meta Product Name

The product name could be set for the application to use. An implementation should look something like:

```js
let unityContext = new UnityContext({
  loaderUrl: "build/myunityapp.loader.js",
  dataUrl: "build/myunityapp.data",
  frameworkUrl: "build/myunityapp.framework.js",
  codeUrl: "build/myunityapp.wasm",
  productName: "React Unity WebGL"
});
```

## Meta Product Version

The product version could be set for the application to use. An implementation should look something like:

```js
let unityContext = new UnityContext({
  loaderUrl: "build/myunityapp.loader.js",
  dataUrl: "build/myunityapp.data",
  frameworkUrl: "build/myunityapp.framework.js",
  codeUrl: "build/myunityapp.wasm",
  productVersion: "8.0.0"
});
```

