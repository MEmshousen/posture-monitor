# Glossary

**Good posture (baseline)**: how the user sits when sitting well, captured once by calibration. Everything is judged relative to this, never against fixed rules.

**Calibration**: the act of recording the user's baseline while they sit well.

**Slouch**: the user's posture drifting past a threshold away from their own baseline (head dropping or moving forward, shoulders rounding).

**Nudge**: a macOS notification plus a sound, telling the user to fix their posture or refocus.

**Posture log**: a local record of posture scores over time. Never contains images or video.

**Focus loss**: any of three conditions that earn a nudge: *looking away*, *away from desk*, or a *sitting streak* that has run too long.

**Looking away**: the user's head is turned away from the screen for longer than a threshold.

**Away from desk**: no person is in view. Nothing is judged and no nudges fire while away.

**Sitting streak**: continuous time at the desk without a break. Ends when the user is away long enough to count as a break.

**Paused**: the monitor is not judging anything, either because the user paused it or because a video call is using the camera.

**Cooldown**: the minimum quiet time after a nudge before another nudge of the same kind.
