# SmartCast Android starter (v0.3.0)

SmartCast is a local-network casting prototype for Android 8+ and Android 14 tablets.

## Included in this build
- Native Android app with Receive and Send modes.
- Built-in local HTTP/WebSocket server on port 8080.
- Browser sender page at `http://TABLET-IP:8080/sender`.
- Receiver page at `http://TABLET-IP:8080/receive`.
- WebRTC video/audio stream path between compatible browser sender and receiver.
- Video/audio file picker in the in-app WebView.
- Dark/light native shell and custom launcher icon.
- GitHub Actions workflow for a debug APK.

## Hotspot setup
1. On the Android phone, enable Personal Hotspot.
2. Connect the Samsung Tab A8 to that hotspot.
3. Open SmartCast on the tablet and select Receive.
4. Use the sender address shown by the app from the phone browser.
5. Select a supported video/audio file and start casting.

The app does not silently enable Android hotspot; Android requires the user to enable hotspot in system settings.

## Important current limitations
- Screen mirroring is browser/platform dependent; Android Chrome generally requires a secure context for `getDisplayMedia`. A native sender using Android MediaProjection is a separate implementation stage and requires explicit user approval.
- The current WebRTC signalling prototype is not yet a production multi-room/multi-receiver implementation. Multiple independent simultaneous media sessions require per-session signalling and receiver UI.
- Browser media file streaming is supported only where the browser exposes `captureStream()` for the selected media.
- This is an installable development build, not a certified Google Cast/Miracast receiver.

## Build APK
Push the project to GitHub, then open Actions and run **Build SmartCast APK**. Download `SmartCast-debug-apk` from the completed workflow's Artifacts section.
