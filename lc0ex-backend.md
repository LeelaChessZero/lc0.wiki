"lc0ex runtime" (it's not late to change the name yet if there are better ideas) allows to use Triton (or any other kernel language, i.e. Pallas/Mosaic GPU, Gluon, TileIR, cuteDSL) to write kernels.

## tl;dr how to try

(as of 2026-08-16, likely they will be moved to the LeelaChessZero repo soon.)

1. `git clone --recurse-submodules https://github.com/mooskagh/lczero-triton.git`
2.
```
uv run --frozen --package lczero-triton lczero-triton graph \
    --network /path/to/BT4-1024x15x32h-swa-6147500.pb.gz \
    --output /tmp/output.lc0ex \
    --batch-size 1-15,16-288:16,300
```
(pick for which batch sizes you want to compile; it's comma separated list of values or ranges with optional :step param. Every batch compiles for ≈30 seconds, so adding more is quite noticeable).

3. `git clone -b lc0ex https://github.com/mooskagh/lc0.git`
4. `./build.sh -Dlc0ex-runtime=true`
5. `./lc0 -b lc0ex-cuda -w /path/to/BT4-1024x15x32h-swa-6147500.pb.gz -o lc0ex=/tmp/output.lc0ex`


## Description

Triton is an optimizing compiler by OpenAI.
It provides a more convenient block-level way to write kernels than e.g. raw CUDA, and allows to autotune and compile for a specific GPU version.
However, by far, the most convenient way to use it, is from Python. Therefore, we'll need to compile kernels outside of Lc0.  
Ah, and also it supports AMD, so maybe we'll have a decent performance there too.

On one hand, it allows lots of flexibility (kernels can be written and compiled separately, in any language, without slowing down Lc0 compilation time, etc). On the other, for every `(GPU model, NN architecture)` pair we'll need a separate `lc0ex` file.

So, how it works:

### lc0ex file

[lc0ex](https://github.com/mooskagh/lc0/blob/lc0ex/proto/lc0ex.proto) file is an "Executable" for GPU (because apparently there's no standard format for that, everybody writes their own runtime). It includes:

1. Definition of named buffers (for a host program to upload/download weights/inputs/outputs)
2. Compiled kernels.
3. "Programs", which are graphs of kernels to run, with specified arguments (buffer). For Lc0, we have a separate program per different batch size. (but `lc0ex` is lc0-agnostic).

### lc0ex compiler

1. Lc0-independent [lc0ex builder helper](https://github.com/mooskagh/lczero-triton/tree/master/packages/lc0ex/src/lc0ex), to conveniently define the graph, do the buffer assignment etc.
2. [BT4 computation graph](https://github.com/mooskagh/lczero-triton/blob/master/packages/lczero-triton/src/lczero_triton/bt4/network.py), mirroring the CUDA backend.
3. [Triton kernels](https://github.com/mooskagh/lczero-triton/tree/master/packages/lczero-triton/src/lczero_triton/bt4/kernels), which are again CUDA kernels reimplemented in Triton.

Much of the development, and especially items 2 and 3 above used lots of help of "agentic coding". I'll clean them up when we start to optimize them.

### lc0ex runtime

* This [API](https://github.com/mooskagh/lc0/blob/lc0ex/src/neural/backends/lc0ex-cuda/runtime/runtime.h) allows to run the `lc0ex`
* LLM-coded [CUDA implementation](https://github.com/mooskagh/lc0/blob/lc0ex/src/neural/backends/lc0ex-cuda/runtime/lc0ex_cuda.cc)

### lc0ex-cuda backend

* The [backend](https://github.com/mooskagh/lc0/blob/lc0ex/src/neural/backends/lc0ex-cuda/network_lc0ex_cuda.cc) that uses that runtime


