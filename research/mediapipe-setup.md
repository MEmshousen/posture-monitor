# Python and MediaPipe setup on an Apple Silicon (M4) Mac

Researched 2026-12-02 for issue #2. Checked against PyPI, the MediaPipe GitHub releases, the official MediaPipe docs, and a hands-on test on this Mac (M4, macOS, python.org Python 3.14.2).

## Recommendation

- **Use the Python 3.14.2 that is already installed. Don't pin an older Python.** `mediapipe` 1.2.3, the latest release, ships one `py3-none-macosx_11_0_arm64` wheel that works on any Python 3 version, and every dependency has a cp314 or abi3 arm64 wheel. No uv, pyenv or Homebrew Python is needed.
- Set up a project venv: `python3 -m venv .venv && .venv/bin/pip install "mediapipe>=1.2.3,<2"`. Pin the major version, because 1.x replaced the old API.
- Use the **Tasks API**:
  - `mediapipe.tasks.python.vision.PoseLandmarker` with `pose_landmarker_lite.task` for posture.
  - `FaceLandmarker` with `face_landmarker.task` and `output_facial_transformation_matrixes=True` for head pose (looking away).
- Use the **`VIDEO` running mode** (`detect_for_video(image, timestamp_ms)`) from a single capture loop. It is synchronous, so there's no callback threading to manage. Since we only need a few posture samples per second, we can throttle the loop ourselves.
- **Expect the camera to be the bottleneck, not the model.** On the M4 CPU at 1280x720, pose takes about 9-10 ms per frame and face about 5 ms, so both together fit easily within a 30 fps camera.

## Facts

### Python and wheel availability

| Fact | Source |
| --- | --- |
| The latest `mediapipe` is **1.2.3**, uploaded 2026-11-11. Files: `py3-none-macosx_11_0_arm64`, `manylinux_2_28_{aarch64,x86_64}`, `win_{amd64,arm64}`. There's no sdist, so on an unsupported platform pip can't build it. | [PyPI JSON](https://pypi.org/pypi/mediapipe/json), [PyPI files](https://pypi.org/project/mediapipe/#files) |
| The wheel is tagged `py3-none` rather than `cp3xx`. The native code is `mediapipe/tasks/c/libmediapipe.dylib`, which Python loads through `ctypes`, so it doesn't depend on the Python ABI. The METADATA lists classifiers for Python 3.9 to **3.14**. | Inspected the 1.2.3 wheel's `WHEEL`/`METADATA` |
| `pip install --dry-run` on Python 3.14.2 (arm64) resolves to binary wheels only: numpy 2.5.5 cp314, matplotlib 3.11.2 cp314, opencv-contrib-python 5.1.0.95 abi3 `macosx_15_0_arm64`, plus pure-Python absl-py, flatbuffers, sounddevice and certifi. | Local `pip install --dry-run --report` |
| Release history: 0.10.33 → 0.10.35 → **1.0.0 (2026-07-28)** → 1.1.x → 1.2.x. The 1.0.0 notes include "Enforce namespacing conventions for MediaPipe Tasks C and Python APIs" and "Remove MacOS prebuilts". | [GitHub releases](https://github.com/google-ai-edge/mediapipe/releases), [v1.0.0](https://github.com/google-ai-edge/mediapipe/releases/tag/v1.0.0) |
| The 1.2.3 wheel contains only `mediapipe/tasks` and `mediapipe/modules`. **The legacy `mp.solutions.pose` / `mp.solutions.face_mesh` API isn't there.** Tutorials that use `mp.solutions` won't work, so use the Tasks API. | Inspected wheel contents |
| If we ever needed another Python, the options would be the python.org installer (already how 3.14 got here), `brew install python@3.x`, or `uv python install`. **None is needed today.** | n/a |

### Tasks API: PoseLandmarker

- Imports: `import mediapipe as mp`, `mp.tasks.BaseOptions`, `mp.tasks.vision.PoseLandmarker`, `PoseLandmarkerOptions`, `RunningMode`. Create the landmarker with `PoseLandmarker.create_from_options(options)`, which works as a context manager. ([Python guide](https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker/python))
- Options and defaults: `running_mode=IMAGE`, `num_poses=1`, `min_pose_detection_confidence=0.5`, `min_pose_presence_confidence=0.5`, `min_tracking_confidence=0.5`, `output_segmentation_masks=False`, `result_callback` (LIVE_STREAM only). Confirmed in `pose_landmarker.py` in the 1.2.3 wheel.
- Output: `pose_landmarks` has 33 landmarks with normalised x/y, z relative to the hip midpoint, plus `visibility` and `presence`. `pose_world_landmarks` has the same 33 points in metres, with the hip midpoint as origin. ([Overview](https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker))
  - At a desk the hips are usually out of frame, so posture metrics should rely on head, ear and shoulder landmarks and their `visibility`. This is my inference, not a doc claim.
- Models (all float16, 224x224 detector + 256x256 landmarker):

  | Variant | Size | Official link |
  | --- | --- | --- |
  | lite | 5.8 MB | [Hugging Face](https://huggingface.co/litert-community/MediaPipe-PoseLandmarker-Lite/resolve/main/pose_landmarker_lite.task) |
  | full | 9.4 MB | [Hugging Face](https://huggingface.co/litert-community/MediaPipe-PoseLandmarker-Full/resolve/main/pose_landmarker_full.task) |
  | heavy | 30.7 MB | [Hugging Face](https://huggingface.co/litert-community/MediaPipe-PoseLandmarker-Heavy/resolve/main/pose_landmarker_heavy.task) |

  The current docs link to Hugging Face (`litert-community`). The older Google Storage URLs still return identical files, for example `https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_lite/float16/latest/pose_landmarker_lite.task`. Both checked 2026-12-02.

### Tasks API: FaceLandmarker (head pose)

- Options: `running_mode`, `num_faces=1` (temporal smoothing applies only when this is 1), `min_face_detection_confidence`, `min_face_presence_confidence`, `min_tracking_confidence` (all default 0.5), `output_face_blendshapes=False`, **`output_facial_transformation_matrixes=False`**. Confirmed in `face_landmarker.py` in the 1.2.3 wheel. ([Overview](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker))
- Output: `face_landmarks` (478 points), `face_blendshapes` (52 scores), and `facial_transformation_matrixes`. The last is a list of **4x4 numpy arrays** that map the canonical face model to the detected face. The rotation part (upper-left 3x3) gives yaw, pitch and roll for "looking away". The translation is in centimetre-scale units of the canonical model. In our test we saw z ≈ -65 for a portrait.
- Model: `face_landmarker.task`, 3.8 MB, [Hugging Face](https://huggingface.co/litert-community/MediaPipe-FaceLandmarker/resolve/main/face_landmarker.task). The legacy URL `https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/latest/face_landmarker.task` still works.

### Running mode for live video

| Mode | Method | Behaviour |
| --- | --- | --- |
| `IMAGE` | `detect(img)` | Stateless, with no tracking between frames. |
| `VIDEO` | `detect_for_video(img, timestamp_ms)` | Synchronous and uses tracking. Timestamps must increase monotonically. Never drops frames. |
| `LIVE_STREAM` | `detect_async(img, timestamp_ms)` | Asynchronous. Results arrive in `result_callback(result, image, timestamp_ms)` on another thread, and frames are dropped while the model is busy. |

Source: [Pose Python guide](https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker/python).

**For us:** `VIDEO` mode in our own capture loop is simplest. We grab a frame with OpenCV, convert BGR to RGB, wrap it with `mp.Image(image_format=mp.ImageFormat.SRGB, data=rgb)`, then run pose and face on the same frame. Inference takes well under a frame's time, so `LIVE_STREAM`'s frame dropping buys nothing. Pass a monotonic clock in ms (for example `time.monotonic_ns() // 1_000_000`) as the timestamp.

**Delegate:** `BaseOptions.delegate` accepts CPU or GPU, but the 1.2.3 source docstring says "GPU support is currently limited to Ubuntu platforms". On macOS it runs on CPU through XNNPACK. (`base_options.py` in the wheel)

### Frame rate on this M4 (measured)

1.2.3 on Python 3.14.2, CPU (XNNPACK), `VIDEO` mode, 1280x720 RGB frames, mean of 150 frames after 10 warm-up frames. The test images were MediaPipe's own `mediapipe-assets/pose.jpg` and `portrait.jpg` letterboxed to 720p.

| Task | ms/frame | Approx. fps |
| --- | --- | --- |
| PoseLandmarker lite (person tracked) | 8.7 | 115 |
| PoseLandmarker full (person tracked) | 10.3 | 97 |
| PoseLandmarker lite (empty frame, detector runs every frame) | 13.2 | 76 |
| FaceLandmarker + transformation matrix | 5.2 | 192 |

- Pose lite and face together cost about 14 ms per frame, so both fit easily in a 33 ms frame budget at 30 fps.
- We could also process only 5-10 frames per second to save battery and heat.
- A static image repeated is a best case for tracking. A real moving person will cost a bit more but stay within the same order of magnitude.
- The webcam's delivered fps, not inference, will be the ceiling. Logitech's product page only says "1080p" with no fps figure, so measure the Brio 300's actual rate with `cv2.CAP_PROP_FPS` and by timing in the first spike.

### Side notes

- Startup logs show a lot of noise (`Sparsity tensors may not yet be fully supported`, absl warnings). It's harmless. To quiet it, set `GLOG_minloglevel=2` before import, or redirect stderr.
- opencv-contrib-python's arm64 wheel targets macOS 15+ (`macosx_15_0_arm64`), which is fine on this Mac. Plain `opencv-python` is enough for our own code, but mediapipe's own dependency brings in the contrib build.
- The first `import` runs Matplotlib's font cache build once, which takes a few seconds.
