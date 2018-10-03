This page explains the transition, which happened in May/June 2018, from the original engine (lczero.exe) to a completely rewritten engine (lc0.exe). 
The main reason was speed, as lc0.exe is up to 10X faster for Nvidia GPUs.

## Main server vs test server
* For some time, two servers run in parallel to generate games for training
** The "main server" (http://lczero.org) used the old lczero.exe client 
** The "test server" (http://testserver.lczero.org) used the new lc0.exe client.   
* Two separate training pipelines ran on the servers
** The original "main" with net numbering of the type ID527 
** A new bootstrapped "test" with net numbering of the type 10250, a bugfix for 50 move rule and frequent restarts
* The test pipeline  as well as some other issues.

## Closure of old "main" pipeline and of the lczero branch

* On June 2018 lc0.exe was officially ready for GPU use in match play (playing vs other engines, game analysis, etc).
* In August 2018 the old "main" pipeline was stopped, the last net was ID595
* For TCEC Season 13 main server was still competitive to produce the strongest net.


## Runs on the "test pipeline"
Several test were ran on the test pipeline. Many of them had bugs, so comparing them directly is difficult.
* Test run 3 (ID200-?)
  * puct = 1.7
  * ID200 trained from 2.5K steps of random games (Elo on chart shifted down to negative to align with test run 1).
* Test run 2 (ID31-ID76)
  * puct = 2.0
  * ID31 trained from 10K steps of random games
  * By mistake the first few IDs continued training on random games (? This is why the Elo graph goes negative for awhile)
* Test run 1 (ID1-ID27)
  * puct = 1.2
  * ID1 trained from 10K steps of random games

