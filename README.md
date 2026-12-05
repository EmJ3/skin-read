# Skin Read

A phone-friendly web tool that reads visible skin traits from face photos (shine, redness, uneven tone, spots, texture) and suggests three skincare routines at three price points.

- Photos never leave the device: face tracking (MediaPipe Face Landmarker, Apache 2.0) runs in the browser.
- Not medical advice.

`lib/` holds the MediaPipe tasks-vision 1.2.3 runtime and the Face Landmarker model (base64 in `face_model.mjs`).
