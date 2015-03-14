# Usage in ZGameEditor project #

  1. Create ZGE project or use existing one.
  1. Include _ZExternalLibrary_ component for ZgeBox2D library to the _OnLoaded_ section of _ZApplication_.
  1. Initialize the simulation world with `zb2InitWorld()`. This call is usually placed to the _OnLoaded_ section of _ZApplication_ or _OnStart_ section of _AppState_ component.
  1. Regularly step the simulation with `zb2Step()` function. To achieve real-time simulation, the first parameter is usually set to `App.DeltaTime`. This is usually placed to _OnUpdate_ section of _ZApplication_ or _AppState_ components.
  1. Create 2D bodies, change their properties or request their simulation properties (position, rotation, contact points) in your code as needed. Usually, a body is represented by a model instance. In this case, creation of body is done in the _OnSpawn_ section, updating position, rotation and querying in the _OnUpdate_ section, and destroying 2D body in the _OnRemove_ section of the _Model_ or _ModelState_.
  1. On application exit, sestroy the simulation world with `zb2DestroyWorld()` function. This call is usually placed to _OnClose_ section of _ZApplication_ component or _OnLeave_ section of _AppState_.

For examples of usage, see the ZgeBox2D Testbed application at the [download page](http://googledrive.com/host/0BxwfQ8la88oueHUzRDlDTUhNU00/).

# Compiling Android application #

  1. Compile your Android application, e.g., use _Project / Android: Build APK (debug)_ menu item.
  1. Place `libZGEBox2D.so` file to the `libs/armeabi` folder.
  1. Compile the APK again as in step 1.
  1. Deploy the APK file to your Android device and install it in standard way.

_Note 1: The 1st and 2nd steps are required only when the application is built the first time. After that, a single compilation produces correct APK._

_Note 2: Use the step 2 also in the case when updating to a newer version of the ZgeBox2D library._