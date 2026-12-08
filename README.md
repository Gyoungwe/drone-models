# Drone Models (`Gyoungwe/drone-models`)

Public open-source release mirror for **Drone** built-in local System-1 decision models and minimal single-platform ONNX Runtime (`onnxruntime-node`) packages.

## Contents

### `laya-zh-en-v1` (Clean-Open Bilingual ONNX Decision Model)
- **Model**: `drone-laya-zh-en-v1` (`clean-open` tier, 58,724 pruned bilingual vocabulary, FP16 external-data ONNX, **zero private/personal data**).
- **Primary Hub**: `https://huggingface.co/YoungweGao/drone-laya-zh-en-onnx` (with `hf-mirror.com` fallback; this GitHub Release serves as the tertiary mirror).
- **Single-platform ONNX Runtime (`onnxruntime-node@1.31.1`)**: Minimal tarballs per OS/Arch (`darwin-arm64`, `win32-x64`, `win32-arm64`, `linux-x64`) with SHA-256 checksums in `runtime-manifest.json`.

## Upstream Attribution & Licenses

- **Repository & Model Weights**: [Apache-2.0](./LICENSE)
- **Base Decision Architecture**: [`convaiinnovations/laya`](https://huggingface.co/convaiinnovations/laya) (`NandhaKishorM/laya`, Apache-2.0)
- **Base Multilingual Encoder**: [`jhu-clsp/mmBERT-base`](https://huggingface.co/jhu-clsp/mmBERT-base) (Apache-2.0)
- **ONNX Runtime Node.js Binding**: [`onnxruntime-node`](https://github.com/microsoft/onnxruntime) / `onnxruntime-common` (MIT)

## Integrity

Every model file and single-platform runtime tarball is verified by byte length and `SHA-256` checksum recorded in `manifest.json` and `runtime-manifest.json`.
