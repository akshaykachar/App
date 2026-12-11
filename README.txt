PRETEND CAMERA — Android Studio project

What it does:
- Shows a live camera preview (front camera first).
- Plays a short generated beep/click and a white flash animation when the shutter is tapped.
- Switches between front and rear cameras.
- Does NOT capture images or video.
- Does NOT request storage, media, microphone, or internet permissions.
- Uses CameraX Preview only; there is no ImageCapture component or file-writing code.

Build an APK:
1. Install Android Studio on a computer.
2. Extract this ZIP.
3. In Android Studio choose File > Open and select the extracted PretendCameraAndroid folder.
4. Let Gradle sync and install the Android SDK components it requests.
5. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Android Studio will show the APK location, usually app/build/outputs/apk/debug/app-debug.apk.
7. Transfer that APK to the POCO F7 and install it. Android may ask you to allow installation from that file manager.

Notes:
- This source project is provided; a compiled APK is not included.
- First launch asks for Camera permission because the live preview needs it.
- The app deliberately has no photo-taking or saving implementation.
