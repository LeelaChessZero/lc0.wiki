We are [transitioning](https://github.com/LeelaChessZero/lc0/wiki/lc0-transition) to a completely rewritten engine (lc0.exe), from the original (lczero.exe). The main reason is for speed, up to 10X faster for Nvidia GPUs. This page is under construction for instructions on how to install and use the new engine.

* The new lc0 engine is not ready to run self-play training games. For this, see [[Getting Started]].

* To use the engine, first download as below in [Downloading the client and engine](#downloading-the-client-and-engine), then see [[Running Leela Chess Zero in a Chess GUI (lc0)]].

## Downloading the ~~client and~~ engine

* Mac/Linux must compile (instructions TODO -- the README.md in github might be enough?).
* Windows users can download the latest lc0 engine from https://crem.xyz/lc0. 
  * Nvidia GPU: lc0-win-YYYYMMDD-cuda92-cudnn714-*.7z 
  * Other GPU: lc0-cl-MMDD.zip
  * CPU: ~~lc0-blas-MMDD.zip~~ For now this build is broken, use the lc0-cl build above instead, it will work for CPU also(?)
  * [[Changelog|https://crem.xyz/lc0/changelog.txt]]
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

## Debug output

Enable debug output with `--verbose-move-stats`

Example:
```
e2e4 N: 329 (+ 4) (P:38.12%) (Q: -0.2325) (U: 0.2394) (Q+U: 0.0069) (V: 0.0160) 
 ^      ^    ^      ^           ^          ^            ^            ^
 |      |    |      |           |          |            |            Expected outcome for this position, 
 |      |    |      |           |          |            |            directly from NN, -1..1
 |      |    |      |           |          |          Q+U, see below   
 |      |    |      |           |          U from PUCT formula,
 |      |    |      |           |          see below.
 |      |    |      |           Average value of V in a subtree
 |      |    |      Policy prior for this move, from NN, but if Dirichlet
 |      |    |      node is on, it's also added here, 0%..100%
 |      |   How many visits are processed by other threads when this is printed.
 |     Number of visits. The move with maximum visits is chosen for play.
Move

* U = P * Cpuct * sqrt(sum of N of all moves) / (N + 1)
  CPuct is a search parameter, can be changed with a command line flag.
* The move with largest Q+U will be visited next
```


## Command line flags and UCI options

Most options have both a command line flag and a UCI option. In the list below both are listed.
Most of the options should be left default. Here are some common ones you might change:

--weights, --threads, --backend, --backend-opts, --verbose-move-stats

There are also some settings that have different recommended values for different weight files.
See [[clop tuning]] for details.

TBD: If you have multiple GPUs, you can use these with e.g. `--backend=?? --backend-opts=??`

TBD: lc0 does not support Syzygy EGTB yet.

```
  -h,  --help                         Show help and exit.

       Network weights file path
  -w,  --weights=STRING               Network weights file path.
                                      (default: <autodiscover>)

       Number of worker threads
  -t,  --threads=1..128               Number of worker threads.
                                      (default: 2  min: 1  max: 128)

       NNCache size
       --nncache=0..999999999         NNCache size.
                                      (default: 200000  min: 0  max: 999999999)

       NN backend to use 
       --backend=CHOICE               NN backend to use.
                                      (default: cudnn  values: cudnn,cudnn-fp16,opencl,blas,check,random,multiplexing)

       NN backend parameters 
       --backend-opts=STRING          NN backend parameters.

       Scale thinking time 
       --slowmover=0..100             Scale thinking time.
                                      (default: 1.93  min: 0  max: 100)

       Move time overhead in milliseconds 
       --move-overhead=0..10000       Move time overhead in milliseconds.
                                      (default: 100  min: 0  max: 10000)

       Time weight curve peak ply 
       --time-curve-peak=-1e+03..1e+03 Time weight curve peak ply.
                                      (default: 26  min: -1e+03  max: 1e+03)

       Time weight curve width left of peak 
       --time-curve-left-width=0..1e+03 Time weight curve width left of peak.
                                      (default: 67  min: 0  max: 1e+03)

       Time weight curve width right of peak 
       --time-curve-right-width=0..1e+03 Time weight curve width right of peak.
                                      (default: 76  min: 0  max: 1e+03)

       Minibatch size for NN inference 
       --minibatch-size=1..1024       Minibatch size for NN inference.
                                      (default: 256  min: 1  max: 1024)

       Max prefetch nodes, per NN call 
       --max-prefetch=0..1024         Max prefetch nodes, per NN call.
                                      (default: 32  min: 0  max: 1024)

       Cpuct MCTS option 
       --cpuct=0..100                 Cpuct MCTS option.
                                      (default: 3.4  min: 0  max: 100)

       Initial temperature 
       --temperature=0..100           Initial temperature.
                                      (default: 0  min: 0  max: 100)

       Moves with temperature decay 
       --tempdecay-moves=0..100       Moves with temperature decay.
                                      (default: 0  min: 0  max: 100)

       Add Dirichlet noise at root node 
  -n,  --[no-]noise                   Add Dirichlet noise at root node.
                                      (default: false)

       Display verbose move stats 
       --[no-]verbose-move-stats      Display verbose move stats.
                                      (default: false)

       Enable smart pruning 
       --[no-]smart-pruning           Enable smart pruning.
                                      (default: true)

       Virtual loss bug 
       --virtual-loss-bug=-100..100   Virtual loss bug.
                                      (default: 0  min: -100  max: 100)

       First Play Urgency Reduction 
       --fpu-reduction=-100..100      First Play Urgency Reduction.
                                      (default: 0.9  min: -100  max: 100)

       Length of history to include in cache 
       --cache-history-length=0..7    Length of history to include in cache.
                                      (default: 7  min: 0  max: 7)

       Policy softmax temperature 
       --policy-softmax-temp=0.1..10  Policy softmax temperature.
                                      (default: 2.2  min: 0.1  max: 10)

       Allowed node collisions, per batch 
       --allowed-node-collisions=0..1024 Allowed node collisions, per batch.
                                      (default: 32  min: 0  max: 1024)

       Backpropagation gamma 
       --backpropagate-beta=0..100    Backpropagation gamma.
                                      (default: 1  min: 0  max: 100)

       Backpropagation beta 
       --backpropagate-gamma=-100..100 Backpropagation beta.
                                      (default: 1  min: -100  max: 100)

       Do debug logging into file 
  -l,  --debuglog=STRING              Do debug logging into file.
```

