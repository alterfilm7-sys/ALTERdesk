# Modele AI dla ALTERdesk

Pobierane przez ALTERdesk przy pierwszym użyciu narzędzia „Popraw” (sprawdzane sumą SHA-256).

- `upscale-x4.onnx` – Real-ESRGAN `realesr-general-x4v3` + `realesr-general-wdn-x4v3` (xinntao/Real-ESRGAN, licencja BSD-3-Clause), wagi obu modeli mieszane w grafie (suwak „wygładzanie”).
- `denoise.onnx` – FFDNet color (cszn/KAIR, licencja MIT).

Przekonwertowane z oryginalnych wag PyTorch do ONNX bez zmian w samych wagach.
