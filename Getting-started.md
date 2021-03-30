Welcome to UnityCefSharp! In this article we'll walk through setting up your project, scene and adding our first Cef instance to render our UI.

### Preparing your project
At the moment, you will manually have to run `CefServer.exe <instance ID>` to serve as your "server".

Copy all DLLs except `UnityEngine.dll` from `CefClient/bin/Release` to `<somewhere in your project>/Plugins`.

### Setting up your scene
From `CefClient.dll` add `InstanceManager` to an empty `GameObject`, and set `Instance ID` to the same value you provided for `CefServer.exe`.

### Creating our first Cef instance
Create a new `MonoBehaviour`, and on `Awake` we can call `InstanceManager.Instance.CreateCefInstance(<width>, <height>, <url>)`.

Store this Cef instance in a variable in your class.

Now in `OnGUI` we can check if `CefInstance.ViewTexture` is not `null`. If this is the case, we can use this line of code to render it to our screen:
`GUI.DrawTexture(new Rect(0, 0, <width>, <height>), CefInstance.ViewTexture)`

Start your game, and a Chromium window should appear on your screen!