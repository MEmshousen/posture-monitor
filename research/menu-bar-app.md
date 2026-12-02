# Menu-bar app with notifications and sound in Python

Answers issue #3. Researched 2026-12-02 on an Apple M4 Mac running macOS (Darwin 27) with python.org Python 3.14.2.

## Recommendation

- **Use PyObjC directly**, not rumps. That means `NSStatusItem` plus `NSMenu` for the icon and menu, `UNUserNotificationCenter` for the **nudge** notification and `NSSound` for its sound. rumps is a thin wrapper, but it has had no release since 2022 and its notifications use the API Apple deprecated in macOS 11. Our menu is only four items, so writing the PyObjC calls ourselves costs little.
- **Develop as a script, ship as a `.app`.** With python.org Python, a script run in Terminal can already post notifications and use the camera:
  - Notifications are attributed to "Python" (`org.python.python`).
  - Camera permission is granted to Terminal.

  For daily use, bundle the app with **py2app** (or Briefcase) and give it:
  - our own bundle ID
  - `LSUIElement=true` (menu bar only, no Dock icon)
  - `NSCameraUsageDescription`
  - a stable code signature (ad-hoc is enough on one Mac)
- **Start at login** from the `.app` with `SMAppService.mainApp.register()` (macOS 13+). A script can use a user LaunchAgent plist in `~/Library/LaunchAgents` with `RunAtLoad`.
- **Threading:**
  - AppKit owns the main thread (`NSApplication.run()` / `AppHelper.runEventLoop()`).
  - The OpenCV + MediaPipe loop runs in a `threading.Thread`.
  - That thread hands each new state (good / slouch / paused) back to the main thread with `PyObjCTools.AppHelper.callAfter`. That call updates the icon and posts the nudge.
  - Ask for camera access with `AVCaptureDevice.requestAccessForMediaType_` on the main thread before starting the camera thread. OpenCV cannot show the permission prompt from a background thread.

## Facts and sources

### Library choice

| Option | Status | Notes |
|---|---|---|
| rumps | Last PyPI release 0.4.0, 2022-10-15 ([PyPI JSON](https://pypi.org/pypi/rumps/json)). The repo is not archived and has 82 open issues ([GitHub](https://github.com/jaredks/rumps)). | `rumps.notification` uses `NSUserNotificationCenter` ([source](https://github.com/jaredks/rumps/blob/master/rumps/notifications.py)). When run as a script it fails unless `Info.plist` has `CFBundleIdentifier`. The library's own fix patches the interpreter's Info.plist: `/usr/libexec/PlistBuddy -c 'Add :CFBundleIdentifier string "rumps"' …`. |
| PyObjC (direct) | 13.1, released 2026-11-24. Supports Python 3.10 to 3.15, including 3.14 ([PyPI](https://pypi.org/project/pyobjc/)). | Wraps all the frameworks we need: AppKit, UserNotifications, AVFoundation, ServiceManagement. |
| desktop-notifier | v6.3.0, released 2026-11-29 ([releases](https://github.com/samschott/desktop-notifier/releases)). | Uses `UNUserNotificationCenter` through rubicon-objc. It is a possible notification-only helper, but it needs a running CFRunLoop and has an async API ([README](https://github.com/samschott/desktop-notifier)). |

- `NSUserNotificationCenter` has been deprecated since macOS 11: "All NSUserNotifications API should be replaced with UserNotifications.frameworks API" ([Apple](https://developer.apple.com/documentation/foundation/nsusernotificationcenter)). That rules out building new code on rumps' notifications.
- **Status icon color:** `NSStatusItem.button` takes an `NSImage` ([Apple](https://developer.apple.com/documentation/appkit/nsstatusitem)).
  - Template images contain "only black and clear colors" and the system tints them ([Apple](https://developer.apple.com/documentation/appkit/nsimage/istemplate)).
  - For good / slouch / paused colors, set `image.setTemplate_(False)` on colored images, or use a template glyph and change only the shape.
- **Sound:** `NSSound` "executes this call asynchronously so that it doesn't interrupt the functioning of your app" ([Apple](https://developer.apple.com/documentation/appkit/nssound)). Built-in sounds live in `/System/Library/Sounds` (Glass, Ping, Pop, Tink and others), for example `NSSound.soundNamed_("Glass").play()`.
  - A notification can also carry its own sound. Playing it ourselves means the nudge still makes a sound when the user has muted notification sounds for the app. Whether that is wanted is a product decision.

### Notifications: script versus bundle

- Use `UNUserNotificationCenter`. Apps must call `requestAuthorization(options:)` before scheduling. The first call prompts the user, and the system remembers the answer ([Apple](https://developer.apple.com/documentation/usernotifications/unusernotificationcenter/requestauthorization(options:completionhandler:))). Any thread may use the shared center ([Apple](https://developer.apple.com/documentation/usernotifications/unusernotificationcenter)).
- A process **without an app bundle** crashes on `UNUserNotificationCenter.current()` with `NSInternalInconsistencyException: bundleProxyForCurrentProcess is nil: mainBundle.bundleURL` ([Apple forums 724249](https://developer.apple.com/forums/thread/724249)).
- desktop-notifier says `UNUserNotificationCenter` "only allows signed executables". It also says "the installer from python.org provides a properly signed Python framework but homebrew does not", and that frozen apps need at least an ad-hoc signature ([README](https://github.com/samschott/desktop-notifier#notes-on-macos)).
- **Verified on this Mac:**
  - `python3` is the python.org 3.14.2 framework build. It is signed with Team ID `BMM5U3QVKW` and the hardened runtime flag.
  - It runs inside `Python.framework/.../Resources/Python.app`, so in a scratch venv `NSBundle.mainBundle()` returned bundle ID `org.python.python`.
  - `UNUserNotificationCenter.currentNotificationCenter()` returned a center without crashing.
  - Conclusion: **notifications work from a Terminal script**, but they are labeled "Python" and permission is shared with every Python script. I did not call `requestAuthorization`, so as not to trigger a permission prompt.
- A bundled `.app` with its own `CFBundleIdentifier` gets its own name, icon and notification settings in System Settings.

### Camera permission (TCC)

- On macOS 10.14 and later, the user must grant camera access to each app. The `Info.plist` must contain `NSCameraUsageDescription`, and under the hardened runtime or sandbox the app needs the `com.apple.security.device.camera` entitlement, "Otherwise, the system terminates your app" ([Apple: requesting authorization](https://developer.apple.com/documentation/avfoundation/requesting-authorization-to-capture-and-save-media), [NSCameraUsageDescription](https://developer.apple.com/documentation/bundleresources/information-property-list/nscamerausagedescription), [camera entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.security.device.camera)).
- **Script in Terminal:** TCC charges access to the "responsible code", which can differ from the process making the call ([Apple DTS, forums 731504](https://developer.apple.com/forums/thread/731504)). For a tool started from Terminal, that is the terminal app. So the prompt and the System Settings entry show Terminal (or iTerm, VS Code, …), and the grant covers every script run from that terminal. This is an inference, and the widely observed behavior: in an Apple forums thread on camera access from a command-line tool, a developer reports it "works only from terminal" and crashes over SSH or when launched as an external process ([forums 111100](https://developer.apple.com/forums/thread/111100)). *Confirm on first run.*
- **Bundled .app:** the app gets its own TCC entry. Apple DTS advice assumes a **stable code-signing identity** ("without that, you'll see weird behaviour"). With ad-hoc signing, expect to re-grant camera access after rebuilds. *Not verified here.*
- **Run by launchd (LaunchAgent) as a bare script:** which entry TCC charges is unclear (there is no terminal parent). *Unverified*, which is another reason to launch the `.app` at login rather than a raw script.
- **OpenCV caveat** ([cap_avfoundation_mac.mm](https://github.com/opencv/opencv/blob/4.x/modules/videoio/src/cap_avfoundation_mac.mm)): when access is not yet authorized, `cv2.VideoCapture` calls `requestAccessForMediaType`. On a non-main thread it prints "can not spin main run loop from other thread, set OPENCV_AVFOUNDATION_SKIP_AUTH=1 … and perform it in your application", and opening the camera fails. So ask for camera access ourselves on the main thread, and start capture only after access is granted.

### Packaging

- **py2app** 0.28.10 (2026-02-13) requires Python 3.10 or later and added Python 3.14 support in 0.28.9. It is maintained by Ronald Oussoren, who also maintains PyObjC ([PyPI](https://pypi.org/project/py2app/)). The plist keys go in `setup.py` `options={'py2app': {'plist': {...}}}`. rumps' README recommends `LSUIElement: True` for menu-bar apps ([rumps](https://github.com/jaredks/rumps)). `py2app -A` (alias mode) gives a fast dev loop.
- **Briefcase** 0.4.7 (2026-10-27) lists Python 3.11 to 3.15 ([PyPI JSON](https://pypi.org/pypi/briefcase/json)):
  - `permission.camera` produces both `NSCameraUsageDescription` and the camera entitlement.
  - `info` and `entitlement` tables add arbitrary keys, so `LSUIElement` can go under `info`.
  - `--adhoc-sign` produces an app that runs only on this machine ([Briefcase macOS docs](https://briefcase.beeware.org/en/stable/reference/platforms/macOS/index.html)).

  Briefcase is the heavier tool but does the signing for us.
- `LSUIElement`: "the app is an agent app that runs in the background and doesn't appear in the Dock" ([Apple](https://developer.apple.com/documentation/bundleresources/information-property-list/lsuielement)).
- Our MediaPipe wheels are native code, so whichever bundler we pick must copy them in. This is untested here and belongs to the build ticket.

### Start at login

- `SMAppService` (macOS 13+) registers login items, LaunchAgents and LaunchDaemons that live inside the app bundle. `SMAppService.mainApp` "configure[s] the main app to launch at login". `register()` can return `kSMErrorLaunchDeniedByUser` until the user approves it ([Apple](https://developer.apple.com/documentation/servicemanagement/smappservice), [mainApp](https://developer.apple.com/documentation/servicemanagement/smappservice/mainapp), [register()](https://developer.apple.com/documentation/servicemanagement/smappservice/register())). This needs a `.app`.
- Without a bundle, use a plist in `~/Library/LaunchAgents` ("Per-user agents provided by the user", `man launchd`) with `ProgramArguments` and `RunAtLoad`, plus `KeepAlive` if we want automatic restart (`man launchd.plist`). Load it with `launchctl bootstrap gui/$(id -u) <plist>`.

### Camera loop and the AppKit event loop

- AppKit UI objects (status item, menu) must be touched on the main thread, which runs the event loop. `AppHelper.runEventLoop()` "doesn't return unless it throws an exception". `AppHelper.callAfter(func, …)` will "Call function on the main thread. Returns immediately", and `callLater(delay, …)` does the same after a delay ([PyObjC AppHelper](https://pyobjc.readthedocs.io/en/latest/api/module-PyObjCTools.AppHelper.html)).
- Pattern:
  1. On the main thread: build the menu, check `AVCaptureDevice.authorizationStatusForMediaType_` and request access if needed.
  2. Start a daemon `threading.Thread` that runs `cv2.VideoCapture` → MediaPipe → posture judgment at a few frames per second.
  3. On each state change, the worker calls `AppHelper.callAfter(update_icon, state)`. Nudges go through the same path (notification plus `NSSound`).
  4. Menu actions (Pause, Calibrate) set a `threading.Event` or put a command on a `queue.Queue` that the worker reads. Pause should release the camera.
- An alternative is an `NSTimer` (or `rumps.Timer`) on the main thread that grabs one frame per tick. It is simpler, but MediaPipe inference would block the menu, so the background thread is preferred.
