# Extended Reality XR

> Unity scripts that place a 3D dragon on a real-world image and let you walk it with a joystick.

Made during a hackathon to show that XR learning and personal branding can work on an ordinary phone, without a headset. When the camera recognises a reference image, the dragon appears on it.

## Files

- `PrefabCreator.cs` - spawns the dragon when AR Foundation detects a tracked image
- `DragonController.cs` - moves and turns the dragon with an on-screen joystick

## How to use

This repository contains the scripts only.
1. Create a Unity project with **AR Foundation** and the **ARCore** plugin (or **ARKit** for iOS).
2. Import a joystick package that provides `FixedJoystick`, such as **Joystick Pack**.
3. Add `PrefabCreator` to the object that has the `ARTrackedImageManager`, then assign a dragon prefab and an offset.
4. Add `DragonController` and a `Rigidbody` to the dragon prefab.
5. Create a reference image library, assign it to the tracked image manager, and build to a supported phone.

The scripts use the `trackedImagesChanged` event, which newer AR Foundation versions replace with `trackablesChanged`.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
