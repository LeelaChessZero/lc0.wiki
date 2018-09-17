Lc0 has three main parts: 
* network (e.g. weights_run1_20703.pb.gz): Tunes the Neural Net's evaluation function.
* engine (lc0.exe): Does the tree search and calls the NN to get evaluations. 
* client (client.exe): Gets the latest network from the server, generates self-play games, and uploads the training data to the server.

If you want to help the project by donating your GPU time, you need all three of these, and you should run client.exe. The client will automatically run lc0.exe, and ask the server what to do. If this doesn't work right away try debugging by running lc0.exe from the command line and typing `go nodes 100`.

If you want to use Lc0 to play or analyze games, you don't need client.exe, just lc0.exe and a strong network file.

## Downloading the client and engine

* Client can be downloaded from https://github.com/LeelaChessZero/lczero-client/releases
* For engine - Mac/Linux must compile (instructions TODO -- the README.md in github might be enough?).
* For engine Windows users can download the latest lc0 engine from https://github.com/LeelaChessZero/lc0/releases
  * Nvidia GPU with cuda required: lc0-windows-cuda-zip 
  * Other GPU cases: lc0-windows-opencl.zip
  * CPU: lc0-windows-blas.zip
  * [[Changelog|https://github.com/LeelaChessZero/lc0/blob/master/changelog.txt]]
* If you have an Nvidia GPU, you can download CUDA and CUDNN to get up to 10X better performance.
  * Download CUDA 9.2 `exe (local)` base installer: https://developer.nvidia.com/cuda-downloads
  * You do not have to execute the installer. Instead, open the CUDA base installer with 7-Zip and extract the following .dll files:
    * cuda_9.2.88_win10.exe\cublas\bin\cublas64_92.dll
    * cuda_9.2.88_win10.exe\cudart\bin\cudart64_92.dll
  * Download cuDNN v7.1.4 library: https://developer.nvidia.com/cudnn
    * Note: you will need to create a free Nvidia developer account to download cuDNN.
  * Open the cuDNN library with 7-Zip and extract the following .dll files:
    * cudnn-9.2-windows10-x64-v7.1.zip\cuda\bin\cudnn64_7.dll
  * Place all the above .dll files into the same directory with lc0.exe.
* Download the latest network from http://lczero.org/networks
  * e.g. weights_476.txt.gz
  * Place in the same directory with lc0.exe
* For easier debug, verify install by running from command line (cmd.exe)
  * cd to directory with lc0.exe
  * run `lc0.exe --debuglog=log.txt`
    * Most recent weights file in that directory will be used automatically.
    * Add `--weights=c:\path\to\weights_476.txt.gz` to specify manually.
  * Example expected output:
```
       _
|   _ | |
|_ |_ |_| built Jul  8 2018
```
  * Type `go nodes 100`
  * Example expected output:
```
go nodes 100
Found network file: C:\Users\aolsen\Desktop\Engines\lc0-win-20180708-cuda92-cudnn714/weights_476.txt.gz
Creating backend [cudnn]...
info depth 2 seldepth 2 time 28 nodes 2 score cp 21 hashfull 0 nps 71 pv c2c4 g8f6
info depth 2 seldepth 3 time 39 nodes 4 score cp 19 hashfull 0 nps 102 pv c2c4 e7e5 g2g3
info depth 2 seldepth 4 time 56 nodes 15 score cp 20 hashfull 0 nps 267 pv c2c4 c7c5 g1f3 g8f6
info depth 2 seldepth 5 time 73 nodes 34 score cp 20 hashfull 0 nps 465 pv c2c4 c7c5 g1f3 g8f6 b1c3
info depth 2 seldepth 6 time 92 nodes 73 score cp 20 hashfull 0 nps 793 pv c2c4 c7c5 g1f3 g8f6 b1c3 e7e6
info depth 2 seldepth 7 time 111 nodes 121 score cp 20 hashfull 0 nps 1090 pv c2c4 c7c5 g1f3 g8f6 b1c3 b8c6 d2d4
info depth 2 seldepth 7 time 114 nodes 121 score cp 20 hashfull 0 nps 1061 pv c2c4 c7c5 g1f3 g8f6 b1c3 b8c6 d2d4
bestmove c2c4
```
  * type `quit` to exit the program.
* Common problems
  * lc0.exe exits without printing anything
    * Double check you have cublas64_92.dll, cudart64_92.dll, and cudnn64_7.dll in the same directory as lc0.exe
  * `CUDA driver version is insufficient for CUDA runtime version`
    * You need 397.44 or newer. Download latest from nvidia's website.
  * `error Network weights file not found`
    * Download the latest weights from http://lczero.org/networks and place in the same directory as lc0.exe.
    * OR: point to the weights using `--weights=c:\path\to\weights_476.txt.gz`
  * If there are other problems, please upload `log.txt` to the discord chat #help channel.


## Support

Join the [discord](https://discord.gg/pKujYxD) for quick help, it is usually very active.

