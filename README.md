# Stillroom models

Models Stillroom downloads on request. Nothing here runs unless the user turns the feature on and agrees to the download.

## SFace face-recognition model (`sface-2021dec`)

Release asset: `SFace.mlpackage.zip`. Stillroom downloads it when **Recognise people** is first turned on (Settings › Analysis), checks it against a fixed SHA-256 and runs it only on the user's Mac.

- **Model:** SFace, a MobileFaceNet trained with the SFace loss (Zhong et al., *SFace: Sigmoid-Constrained Hypersphere Loss for Robust Face Recognition*, IEEE TIP 2021).
- **Source:** `face_recognition_sface_2021dec.onnx` from the [OpenCV model zoo](https://github.com/opencv/opencv_zoo/tree/main/models/face_recognition_sface), converted unchanged to Core ML (float32) with coremltools. Input: an aligned 112 × 112 RGB face. Output: a 128-number embedding.
- **Licence:** Apache-2.0, as published by OpenCV (see `LICENSE`).
- **Training data:** the SFace paper reports training on research face datasets (CASIA-WebFace, VGGFace2, MS-Celeb-1M). Their terms may restrict use; check them before relying on this model commercially.
- **SHA-256 of `SFace.mlpackage.zip`:** `a8cf7cc90f1e4ee7f1e356073364b2a2385ad7d1f7a7ac884eae858355ef2a11`
