# Season 13

### Context

Given the following series of circumstances:

1) The LCZ project and dev team are focused on promoting the test pipeline to become the main pipeline
2) S13 appears likely to not have a GPU
3) `lc0` has known performance/optimization problems on CPU, and such problems are not an immediate concern for 1)
4) The test pipeline in the future is likely to produce significantly stronger and higher ceiling networks than the original/current run has to date, and so S13 will not be representative of future Leela performance regardless of how much effort we spend optimizing current engines, nets, and settings

...we thus propose the following settings for TCEC Season 13:

For a variety of reasons, including (but not limited to) publicity and active maintenance, we will choose some net from the recent main pipeline (46x/47x and above). In theory, any such net will be suitable, but we will keep updated a particular choice that appears to be locally better than its neighbors.

In the likely case that no GPU is available, the MKL-enabled `lczero` v0.10 release [binary](https://github.com/glinscott/leela-chess/releases/download/v0.10rc1/lczero10_mkl_bmi2_and_popcnt.zip) previously used in S12 will be suitable for use in S13. (See above.)

If a GPU somehow becomes available, we will invest a bit more effort into creating an appropriate `lc0` binary for use.

To re-emphasize point number 4): the developers don't really care all that much if S13 has a GPU or not. We are focused on making a much stronger entry into S14, when it will be more important to have a GPU.

Update: Apparently, the plan is to have 2x 1080 TIs available for use, with a target date of August 1st. At this time, the developers are uncertain how much time/effort will be dedicated to optimizing lc0 for S13, given our focus on test pipeline promotion. Stay tuned.

### lczero on CPU settings
We suggest the following settings for TCEC Season 13:

In the likely case that no GPU is available, the MKL-enabled `lczero` v0.10 release [binary](https://github.com/glinscott/leela-chess/releases/download/v0.10rc1/lczero10_mkl_bmi2_and_popcnt.zip) previously used in S12 will be suitable for use in S13.

These settings will at any time be suitable for use in bonus matches or league matches. Although they are generally suitable, we reserve the right to tweak the individual parameters up until such time as S13 actually begins, so we respectfully request that TCEC periodically check this particular page for updated settings.

These are the latest command line options and UCI settings we prefer TCEC to use (in addition to the Syzygy TableBase which is already configured):

```
./lczero.exe -w weights_483.txt.gz --softmax_temp 1.67

setoption name Threads value 43
setoption name SlowMover value 110
setoption name Puct value 1.5
setoption name FPU Reduction value 0.27
setoption name SyzygyPath value C:/Syzygy/
```

(Latest main nets available here: http://lczero.org/networks)


### lc0 on GPU settings

Default search settings should be  good for TCEC. Batchsize could be increased from 256 default to 512. We are working on getting some basic instructions operational shortly. There is proof of concept of lc0 working reasonably well on 2x 1080 TI, but further optimizations remain in reach. Stay tuned.

# Bonus games 7-10-2018
TheAnswer volunteered 2x1080 ti via ssh access and uploaded kb3 and id481 which was the latest at the time I think. And 482 came out shortly after but seemed worse in most of aloril's tests. We made a kb3.sh and a 481.sh which would load lc0 with the appropriate tunes and `./lc0 --backend=multiplexing '--backend-opts=a(backend=cudnn,threads=2,gpu=0),b(backend=cudnn,threads=2,gpu=1)' -t 4` (kb1 and default respectively with increased move overhead to help with latency). It is hoped that he is using this way of starting it instead of lc0 so he has appropriate settings. When asked KM said he is using uci defaults.

My tests are all 1080 ti vs 16 CPU at 6+6 https://docs.google.com/spreadsheets/d/1yxri9LRpVH2TMWjgUDuw-V2jfpNs0pkNqNNJ3sHuttA/edit#gid=1909257138

KB3 results
```
Score of lc020180622 kb3 kb1 tune vs andscacs 0.93 16CPU: 7 - 3 - 20 [0.567]
Elo difference: 46.60 +/- 72.07
```

```
Score of lc0 timePR 20block-kb3 kb1 tune vs andscacs 0.93 16CPU: 14 - 5 - 29 [0.594]
Elo difference: 65.92 +/- 61.80
```
```
kb3 w/ 457 tune
Score of andscacs 0.93 16CPU vs lc020180622 kb3 w/ 457 tune: 4 - 6 - 11 [0.452]
Elo difference: -33.19 +/- 105.57 (note reversed, because for someone reasons wouldn't start other way, so negative means leela won)
```
4xx results
```
Score of lc020180622 463 w/ 457 tune vs andscacs 0.93 16CPU: 2 - 3 - 18 [0.478]
Elo difference: -15.12 +/- 66.76
```
```
default tune
Score of lc020180622 457 vs andscacs 0.93 16CPU: 9 - 8 - 11 [0.518]
Elo difference: 12.41 +/- 103.09
```
```
Score of lc020180622 457 tune vs andscacs 0.93 16CPU: 9 - 8 - 13 [0.517]
Elo difference: 11.59 +/- 95.83
```
```
Score of lc020180622 457 kb1 tune vs andscacs 0.93 16CPU: 0 - 2 - 5 [0.357]
Elo difference: -102.11 +/- 134.34
```

3xx results (and best 3xx is about equal to best 4xx as evidenced by today's ~2 +-20 match and many other matches I have seen posted in discord)

```
Rank Name                          Elo     +/-   Games   Score   Draws
0 andscacs 0.93 16CPU            54      59      52   57.7%   61.5%
1 lc0 timePR id389              -37      89      28   44.6%   53.6%
2 lc0 timePR id386              -73      74      24   39.6%   70.8%
```

```
Rank Name                          Elo     +/-   Games   Score   Draws
0 andscacs 0.93 16CPU           -11      62      63   48.4%   49.2%
1 lc0 timePR id389 bs256         11      87      31   51.6%   51.6%
2 lc0 timePR id389               11      90      32   51.6%   46.9%
```

# Some more results for kb3 
From 3 identical gaunlets with kb3(20x256) net as also ID390(15x192) and ID462(15x192), after 50 games for all kb3 seems to do very well but error bars are very big for any conclusions.
Gaunlets will go up to 100 or 200 games each one.

**Lc0 ID462** with latest best jjosh's CLOPed settings for this 450-460 series
```
  Program     CCRL Elo   Error(cl 95%)          Games         Score 
Lc0 ID462     3304.5      ±71             50 (+21,=22,-7)     64.0 %

   vs.                 :  games (  +,  =, -),   (%) :    Diff,    SD, CFS (%)
   Fire 7.1            :     10 (  3,  3, 4),  45.0 :   -36.5,  36.4,   15.7
   Andscacs 0.93       :     10 (  5,  5, 0),  75.0 :   +97.5,  36.4,   99.6
   Gull 3              :     10 (  3,  6, 1),  60.0 :  +111.5,  36.4,   99.9
   Texel 1.07          :     10 (  3,  5, 2),  55.0 :  +143.5,  36.4,  100.0
   Laser 1.5           :     10 (  7,  3, 0),  85.0 :  +207.5,  36.4,  100.0

```


**Lc0 ID390** with default CLOPed settings for this
```
  Program     CCRL Elo   Error(cl 95%)          Games         Score 
Lc0 ID390     3321.0      ±69.8           50 (+24,=18,-8)     66.0 %
 
   vs.                 :  games (  +,  =, -),    (%) :    Diff,    SD,   CFS (%)
   Fire 7.1            :     10 (  1,  4, 5),   30.0 :   -20.0,   35.6,   28.7
   Andscacs 0.93       :     10 (  7,  3, 0),   85.0 :  +114.0,   35.6,   99.9
   Gull 3              :     10 (  4,  4, 2),   60.0 :  +128.0,   35.6,  100.0
   Texel 1.07          :     10 (  8,  2, 0),   90.0 :  +160.0,   35.6,  100.0
   Laser 1.5           :     10 (  4,  5, 1),   65.0 :  +224.0,   35.6,  100.0
```

**Lc0 kb3 b20** net with jjosh's CLOPed settings for it
```
  Program     CCRL Elo   Error(cl 95%)          Games         Score 
Lc0 kb3 20b    3361.9     ±68.0            50 (+26,=19,-5)    71.0 %

   vs.                   :  games (  +,  =, -),   (%) :    Diff,    SD, CFS (%)
   Fire 7.1              :     10 (  2,  5, 3),  45.0 :   +20.9,  34.7,   72.7
   Andscacs 0.93         :     10 (  5,  5, 0),  75.0 :  +154.9,  34.7,  100.0
   Gull 3                :     10 (  4,  6, 0),  70.0 :  +168.9,  34.7,  100.0
   Texel 1.07            :     10 (  8,  1, 1),  85.0 :  +200.9,  34.7,  100.0
   Laser 1.5             :     10 (  7,  2, 1),  80.0 :  +264.9,  34.7,  100.0
```
