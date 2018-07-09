# Season 13

### tl;dr lczero on CPU settings
We suggest the following settings for TCEC Season 13:

In the likely case that no GPU is available, the MKL-enabled `lczero` v0.10 release [binary](https://github.com/glinscott/leela-chess/releases/download/v0.10rc1/lczero10_mkl_bmi2_and_popcnt.zip) previously used in S12 will be suitable for use in S13.

These settings will at any time be suitable for use in bonus matches or league matches. Although they are generally suitable, we reserve the right to tweak the individual parameters up until such time as S13 actually begins, so we respectfully request that TCEC periodically check this particular page for updated settings.

For a variety of reasons, including (but not limited to) publicity and active maintenance, we will choose some net from the recent main pipeline (46x/47x and above). In theory, any such net will be suitable, but we will keep updated a particular choice that appears to be locally better than its neighbors.

These are the latest command line options and UCI settings we prefer TCEC to use (in addition to the Syzygy TableBase which is already configured):

```
./lczero.exe -w weights_475.txt.gz --softmax_temp 1.67

setoption name Threads value 43
setoption name SlowMover value 110
setoption name Puct value 1.5
setoption name FPU Reduction value 0.27
setoption name SyzygyPath value C:/Syzygy/
```

(Latest main nets available here: http://lczero.org/networks)

### Context

Given the following series of circumstances:

1) The LCZ project and dev team are focused on promoting the test pipeline to become the main pipeline
2) S13 appears likely to not have a GPU
3) `lc0` has known performance/optimization problems on CPU, and such problems are not an immediate concern for 1)
4) The test pipeline in the future is likely to produce significantly stronger and higher ceiling networks than the original/current run has to date, and so S13 will not be representative of future Leela performance regardless of how much effort we spend optimizing current engines, nets, and settings

...we thus propose the following settings for TCEC Season 13:

In the likely case that no GPU is available, the MKL-enabled `lczero` v0.10 release [binary](https://github.com/glinscott/leela-chess/releases/download/v0.10rc1/lczero10_mkl_bmi2_and_popcnt.zip) previously used in S12 will be suitable for use in S13. (See above.)

If a GPU somehow becomes available, we will invest a bit more effort into creating an appropriate `lc0` binary for use.


### lc0 on GPU settings

TBD if/when a GPU becomes available (including such things as specifying backends). Default search settings should be  good for TCEC. Batchsize could be increased from 256 default to 512. We are working on getting some basic instructions operational shortly.