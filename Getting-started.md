Welcome to UnityCefSharp! In this article we'll walk through setting up your scene and adding our first Cef instance to render our UI.

### Setting up your scene
Add the `Chromium Manager` script to a game object in your scene. That's it, set a custom port for the event server if you need to.

### Adding our Chromium GUI
Add the `ChromiumGUI` script to a game object in your scene, and tweak the options as you see fit. That's it, it should work out of the box given that the `CefServer` directory is located in the same directory as the `Assets` folder, **not in the `Assets` folder!**