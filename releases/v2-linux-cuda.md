ONNX Runtime 1.31.1 with the CUDA 13 execution provider for Linux x64, and the NVIDIA CUDA 13.0.3 and cuDNN 9.14.0 (cuda13) user-space libraries it loads.

- `redlnx-onnxruntime-linux-x64-cuda-1.31.1.tar.zst`: Microsoft's `onnxruntime-linux-x64-gpu_cuda13-1.31.1.tgz`, libraries unmodified, without headers and the TensorRT provider.
- `redlnx-cuda13-linux-x64.tar.zst`: libcudart.so.13, libcublas.so.13, libcublasLt.so.13 (cuBLAS 13.1.1.3), libcufft.so.12, libcurand.so.10, libnvrtc.so.13, libnvrtc-builtins.so.13.0.
- `redlnx-cudnn9-cuda13-linux-x64.tar.zst`: cuDNN 9.14.0.64 for CUDA 13.

Redistributed under the NVIDIA CUDA and cuDNN license terms included inside the archives; see `NOTICE.txt`. Requires an NVIDIA driver 580 or newer and a Turing (compute capability 7.5) or newer GPU. ONNX Runtime is MIT licensed; its notices are inside the archive.
