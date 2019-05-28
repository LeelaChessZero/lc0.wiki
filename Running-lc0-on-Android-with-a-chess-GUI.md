Follow these simple steps and you'll be running lc0 on your Android device. No root needed. Just the right engine, a weights file and a chess GUI. Here's a small video of the steps just in case you need to see it in action:

https://streamable.com/fozkg

## Get lc0 for Android

Android builds are not official yet, but there are some that you could try already. First [lookup the architecture](https://play.google.com/store/apps/details?id=com.inkwired.droidinfo) of your Android device. In general older devices are 32 bits in which case you must choose the first build. But recent devices are 64 bits so you should choose the second and *faster* one:

| Architecture      |          Engine Download  |
|:------------------|:-------------------------:|
| 32 bits           |   [link](https://github.com/LeelaChessZero/lc0/files/3198046/lc0-blas-armv7.zip)   |
| 64 bits           |   [link](https://github.com/LeelaChessZero/lc0/files/3198047/lc0-blas-aarch64.zip)   |

**Notice**: The current builds are compiled using the latest Android NDK targeting the API Level 28 (equivalent to Android 9 Pie). But they're tested and run on Android 8 & 9. So older Android versions may not work. The plan is to build them for API Level 21 (Android 5.0 Lollipop and up) so they support a wider range of devices.

## Special builds with embedded weights

There are two special test builds for those who couldn't or wouldn't fiddle with UCI Options and full paths, or maybe those using a GUI without that capability. These builds contain a small 48x5 weights file embedded into the engine itself. You'll still be able to use other weights with them, but the embedded weights will load when you didn't specify one. Get them here:

| Architecture  |  Engine with embedded 48x5   |
|:------------------|:-------------------------:|
| 32 bits           |   [link](https://github.com/LeelaChessZero/lc0/files/3228339/lc0-blas-armv7a-48x5.zip)   |
| 64 bits           |   [link](https://github.com/LeelaChessZero/lc0/files/3223915/lc0-blas-aarch64-48x5.zip)   |

For more options, check out the following table with the test builds posted so far by architecture and back-end:

|  Architecture           |   OpenCL  | OpenBLAS  |   Eigen   |
|:------------|:---------:|:---------:|:---------:|
| armv7-a     |           |  [link](https://github.com/LeelaChessZero/lc0/files/3198046/lc0-blas-armv7.zip)   |   [link](https://github.com/LeelaChessZero/lc0/files/3218821/lc0-eigen-armv7a.zip)   |
| aarch64     |   [link](https://github.com/LeelaChessZero/lc0/files/3195564/lc0-aarch64.zip)  |  [link](https://github.com/LeelaChessZero/lc0/files/3198047/lc0-blas-aarch64.zip)   |   [link](https://github.com/LeelaChessZero/lc0/files/3217283/lc0-eigen-aarch64.zip)    |
| cortex a57  |   [link](https://github.com/LeelaChessZero/lc0/files/3218890/lc0-opencl-cortexa57.zip)  |  [link](https://github.com/LeelaChessZero/lc0/files/3217261/lc0-blas-cortexa57.zip)         |   [link](https://github.com/LeelaChessZero/lc0/files/3218822/lc0-eigen-cortexa57.zip)   |

It's better to try first the BLAS and Eigen links, as the OpenCL ones are heavier and they also have some extra requirements:
* Device with OpenCL support (builds are linked to OpenCL version 2.0)
* Expect a very long delay on the first start of the engine and when a different network size is tried. This happens because the OpenCL tuner needs to optimize its parameters to your device.

For more information about the above builds, please browse this PR: https://github.com/LeelaChessZero/lc0/pull/848

## Select a network weights file

The regular nets will work just fine, get one from the usual place:

http://lczero.org/networks

But you could choose a small network like these ones, that will be faster:

https://github.com/dkappe/leela-chess-weights/wiki/Distilled-Networks

## Choose a GUI

Any chess GUI that supports setting the UCI Options should do. DroidFish works quite good:

https://play.google.com/store/apps/details?id=org.petero.droidfish

There is another well-known GUI, *Chess for Android* that is reported to work too:

https://play.google.com/store/apps/details?id=com.google.android.chess

With *Chess for Android* you'll need to employ a little trick though. After installing the engine to the GUI, install the weights file too as if it were another engine. This way the weights file will be copied to the same destination as the engine and the auto-discover will work.

## Install the GUI and copy the engine

You'll need to install DroidFish and give it access to the storage. Then unzip the lc0 engine downloaded in the first step and copy it to the DroidFish/uci folder on your Android device. After that, just open DroidFish and select the engine lc0. But don't start analysis/play yet as you'll have to configure it first.

## Configure the engine

The auto-discover feature for the weights file won't work on Android, since some GUIs import the engine to a private directory. That's why you need to provide the engine with the full path to the weights file. You could use a file manager app that allows copying the full path of a file. Like this one:

https://play.google.com/store/apps/details?id=com.mi.android.globalFileexplorer

Navigate to the weights file you downloaded and copy its full path. Then paste it to the engine options, it's the first one.

If you followed until now then you should have an engine working. Start analysis and watch.
