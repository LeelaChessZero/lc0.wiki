We are [transitioning](https://github.com/LeelaChessZero/lc0/wiki/lc0-transition) to a completely rewritten engine (lc0.exe), from the original (lczero.exe). The main reason is for speed, up to 10X faster for Nvidia GPUs. This page is under construction for instructions on how to install and use the new engine.

* The new lc0 engine is not ready to run self-play training games. For this, see [[Getting Started]].

* To use the engine, first download as below in [Downloading the client and engine](#downloading-the-client-and-engine), then see [[Running Leela Chess Zero in a Chess GUI (lc0)]].

## Downloading the ~~client and~~ engine

* Windows users can download the latest lc0 engine from https://crem.xyz/lc0. 
  * lc0-win-YYYYMMDD-cuda92-cudnn714-*.7z 
* Mac/Linux must compile (instructions TODO -- the README.md in github might be enough?).
* If you have an Nvidia GPU, you can download CUDA and CUDNN to get up to 10X better performance.
  * Download CUDA 9.2 base installer: https://developer.nvidia.com/cuda-downloads
  * Open the CUDA base installer with 7-Zip and extract the following .dll files:
    * cuda_9.2.88_win10.exe\cublas\bin\cublas64_92.dll
    * cuda_9.2.88_win10.exe\cudart\bin\cudart64_92.dll
  * Download cuDNN v7.1.4 library: https://developer.nvidia.com/cudnn
    * Note: you will need to create a free Nvidia developer account to download cuDNN.
  * Open the cuDNN library with 7-Zip and extract the following .dll files:
    * cudnn-9.2-windows10-x64-v7.1.zip\cuda\bin\cudnn64_7.dll
  * Place all the above .dll files into the same directory with lc0.exe.



## Support

Join the [discord](https://discord.gg/pKujYxD) for quick help, it is usually very active.