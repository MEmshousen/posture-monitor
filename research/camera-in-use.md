# How can we tell a video call is using the camera?

Research for ticket #4. Researched 2026-12-02 against the macOS 27.2 SDK headers on an Apple Silicon Mac, plus the open-source projects linked below.

## Recommendation

**Use `AVCaptureDevice.isInUseByAnotherApplication` on the Brio 300's `AVCaptureDevice`, read from Python through PyObjC.** It is true when some *other* process is using the camera. That answers the "our own app always holds the camera" problem directly, with no need to release the camera, look at PIDs, or read logs.

- **Polling:** check it every 1–2 s from the menu-bar app's run loop. The property is also key-value observable, so you can switch to KVO later if polling is too slow.
- **Paused:** when it turns true, enter **Paused** (see GLOSSARY.md) and stop the capture session. When it turns false and stays false for a short grace period (about 5 s), restart capture.
- **Why stop rather than just ignore frames:** macOS lets apps share the camera, so a call still works while we hold it. But stopping our session removes any risk that our session's format/preset limits the call's video quality, and saves power. A side effect: once we stop, the flag stays true only while the call itself uses the camera. That is exactly the signal we want.
- **Fallback, only if the flag proves wrong in testing:** CoreMediaIO `kCMIODevicePropertyDeviceIsRunningSomewhere`, read while *our own* capture is stopped (Paused). It is documented as "running in at least one process" and can't tell "us" from "them", so it is only clean when we are not capturing.
- **Don't use:** unified-log parsing (undocumented, `<private>`-redacted, changes between macOS versions), process-name checks (Meet/Teams in a browser can't be told apart from normal browsing), or microphone-in-use as the main signal (people mute, and many non-call apps use the mic). The mic can be a secondary hint at most.

Minimal sketch (verified to import and run under PyObjC 13.1 on this Mac; the in-use value was only observed as `False` with no call running):

```python
import AVFoundation as AV

def find_camera(name="Brio 300"):
    s = AV.AVCaptureDeviceDiscoverySession.discoverySessionWithDeviceTypes_mediaType_position_(
        [AV.AVCaptureDeviceTypeExternal, AV.AVCaptureDeviceTypeBuiltInWideAngleCamera],
        AV.AVMediaTypeVideo, 0)
    return next((d for d in s.devices() if name in d.localizedName()), None)

cam = find_camera()
call_has_camera = bool(cam and cam.isInUseByAnotherApplication())
```

Packages needed (in the project's own venv): `pyobjc-framework-AVFoundation` (plus `pyobjc-framework-CoreMediaIO` if we build the fallback).

**Still to verify by hand (follow-up for the build ticket):** with the monitor capturing, start a Zoom call, a FaceTime call and a Google Meet call in Chrome/Safari. Confirm the flag flips to true within a couple of seconds and back to false after hanging up. Also check that the call's video quality is unaffected during the overlap before we pause.

## Facts and sources

### Can two apps share the camera at the same time on macOS?

- **Yes.** Apple's AVFoundation header says: "Holding the device lock unnecessarily may degrade capture quality in other applications sharing the device." (`AVCaptureDevice.h`, `-lockForConfiguration:` discussion, macOS SDK). So sharing is the normal case on macOS. Only the *configuration lock* (focus, exposure, active format, frame rate) is exclusive, and holding it is what can degrade the other app. [Apple: lockForConfiguration()](https://developer.apple.com/documentation/avfoundation/avcapturedevice/lockforconfiguration())
- iOS is different: there a camera session is interrupted when another app takes the camera (`AVCaptureSessionInterruptionReasonVideoDeviceNotAvailableWithMultipleForegroundApps`, and the `multitaskingCameraAccess*` properties are `API_UNAVAILABLE(macos)`). Advice about "the camera can only be used by one app" usually comes from iOS or Windows, not macOS. [Apple: AVCaptureSession.InterruptionReason](https://developer.apple.com/documentation/avfoundation/avcapturesession/interruptionreason)
- What can degrade a call: one physical camera can only stream one format at a time, so apps negotiate it. OpenCV's macOS backend (`cv2.VideoCapture`) sets `sessionPreset = AVCaptureSessionPresetMedium`, and takes the configuration lock only briefly when you set `CAP_PROP_FPS` (it unlocks right after). [opencv/modules/videoio/src/cap_avfoundation_mac.mm](https://github.com/opencv/opencv/blob/4.x/modules/videoio/src/cap_avfoundation_mac.mm) *Not verified:* how much a Medium-preset session limits a call app that wants 1080p. This is the main reason to stop capture when Paused rather than keep running.

### Option A (recommended): `AVCaptureDevice.isInUseByAnotherApplication`

- Header text: "Indicates whether the device is in use by another application … Clients can key value observe the value of this property to be notified when another app starts or stops using this device." macOS 10.7+, not available on iOS. [Apple docs](https://developer.apple.com/documentation/avfoundation/avcapturedevice/isinusebyanotherapplication) / `AVCaptureDevice.h`
- "Another application" means our own process's use doesn't count, so it works while we hold the camera.
- Tested on this Mac: readable from PyObjC without camera permission being granted yet (authorization status was "not determined"), and it listed `Brio 300` as an external device. Value seen: `False` (no other app was using the camera). Behaviour during a real call has **not** been tested yet (see "Still to verify").
- Browser calls (Meet, Teams web) capture through a browser helper process, which is still "another application" from our side. Virtual cameras (e.g. Zoom/OBS backgrounds) still open the physical Brio through another process, so they should count too. *Not verified.*
- I found no first-party statement that it is unreliable, and no reproducible report of it being wrong on macOS. A web search turned up nothing either way, which is part of why the manual test is listed above.

### Option B (fallback): CoreMediaIO `kCMIODevicePropertyDeviceIsRunningSomewhere`

- Header (`CMIOHardwareDevice.h`): "`kCMIODevicePropertyDeviceIsRunningSomewhere` – A UInt32 where 1 means that the CMIODevice is running in at least one process on the system and 0 means that it isn't running at all." Selector `'gone'`. [Apple docs](https://developer.apple.com/documentation/coremediaio/kcmiodevicepropertydeviceisrunningsomewhere)
- `kCMIODevicePropertyDeviceIsRunning` (`'goin'`): "0 means the CMIODevice is not performing IO and a value of 1 means that it is." The header does **not** say whether this is per-process. So "running somewhere AND not running here = someone else" is a plausible trick, but it is undocumented. Treat it as unproven.
- The ticket's subtlety is real: while our app is capturing, "running somewhere" is always 1. It only tells us about other apps while we are stopped.
- This is what OverSight (Objective-See's camera/mic monitor) uses to tell whether a camera is **on**. It calls `CMIOObjectGetPropertyData` with the `...IsRunningSomewhere` selector (it uses the CoreAudio constant, which has the same `'gone'` value) and listens for changes. [OverSight `AVMonitor.m`](https://github.com/objective-see/OverSight/blob/main/Application/Application/AVMonitor.m)
- PyObjC exposes `CMIOObjectGetPropertyData`, `kCMIODevicePropertyDeviceIsRunning` and `kCMIODevicePropertyDeviceIsRunningSomewhere` (checked on this Mac). To map an `AVCaptureDevice` to a CMIO object id, use `AVCaptureDevice.connectionID` (this is what OverSight does; on this Mac the Brio's was 40).

### Option C: unified log (which process turned the camera on)

- OverSight only uses the log to find **which PID** is using the camera, not whether it is on. On macOS 14+ it streams `subsystem == 'com.apple.cmio'` and matches messages ending in `"added <private> endpoint <private> camera <private>"`. On 13.3+ it matched `"CMIOExtensionPropertyDeviceControlPID = "` at debug level, and before that `com.apple.SystemStatus` messages. Three different formats across OS versions, with redacted fields, shows how fragile this is. [OverSight `AVMonitor.m`](https://github.com/objective-see/OverSight/blob/main/Application/Application/AVMonitor.m) (`startLogMonitor`)
- We don't need the PID. We only need "someone other than us", and Option A gives that directly. **Rejected.**

### Option D: process checks

- Seeing that `zoom.us` or FaceTime is running doesn't mean a call is active. Browser calls (Meet, Teams web) can't be told apart from ordinary browsing by process name. **Rejected** as a primary signal.

### Option E: microphone in use as a proxy

- CoreAudio has per-process objects (`kAudioHardwarePropertyProcessObjectList`, `kAudioProcessPropertyPID`, `kAudioProcessPropertyBundleID`, `kAudioProcessPropertyIsRunningInput`) in the current macOS SDK (`AudioHardware.h`), so "which app is recording from a mic" is answerable. [Apple: kAudioProcessPropertyIsRunningInput](https://developer.apple.com/documentation/coreaudio/kaudioprocesspropertyisrunninginput)
- But the mic is a poor stand-in for the camera: audio-only calls, dictation and voice memos use the mic without the camera, and our own app never uses the mic. **Rejected** as primary. At most it could be an optional hint.

## Open questions

- Confirm Option A with real Zoom, FaceTime and browser (Chrome and Safari) calls on this Mac. Also confirm it doesn't fire for Continuity Camera or other virtual cameras in ways we don't expect.
- Check whether our capture setup (OpenCV preset vs. a native AVFoundation session at a low resolution) noticeably changes a call's resolution during the 1–2 s before we pause.
