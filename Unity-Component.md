The Unity Component renders your Unity Player. The player can be configured with an [Unity Content](https://github.com/jeffreylanters/react-unity-webgl/wiki/Unity-Content) object.

## Assigning the Unity Content

Once you've created your Unity Content you can pass it on the props of your Unity Component. An implementation could look something like:

```jsx
<Unity unityContent={unityContent} />
```

## Other optional props

### Height and Weight

The default size is 800px width to 600px height. You can easily overrule them by passing the following props.

```jsx
<Unity unityContent={unityContent} height="100%" width="950px" />
```

### ClassName

You can add an optional className to the Unity component.

```jsx
<Unity unityContent={unityContent} className="my-unity-app" />
```