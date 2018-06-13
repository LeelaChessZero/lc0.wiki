We are transitioning to a completely rewritten engine (lc0.exe), from the original (lczero.exe). The main reason is for speed, up to 10X faster for Nvidia GPUs.

See [[Getting Started (lc0)]] for instructions on installing the new engine.

## Main server vs test server
* The [main server](http://lczero.org) is still using the old lczero.exe client. The [test server](http://testserver.lczero.org) is using the new client. Most users should still use the main server, because the test server is still buggy, and we cannot support all users on it yet.
* We recently updated the main server with a bootstrapped net to try to fix a bug with rule50.
* About the usefulness of continuing your client on the main server:
  * We are getting test results about bootstrapping a net to recover from bugs. This could be useful if we need to do it again to fix more bugs, or change network architecture, etc.
  * For the short term (e.g. TCEC Season 13), main server may still produce the strongest net.
  * The current plan is to do a full restart from random net when the new server is ready.
  * Some users may feel the value of these tests and short term gains on the main server are not great enough. If so, please wait for the transition to be complete and join us again for the next run using the new lc0 client.

## Status 
* Test run 3 (ID200-?)
  * puct = 1.7
  * ID200 trained from 2.5K steps of random games (Elo on chart shifted down to negative to align with test run 1).
* Test run 2 (ID31-ID76)
  * puct = 2.0
  * ID31 trained from 10K steps of random games
  * By mistake the first few IDs continued training on random games (? This is why the Elo graph goes negative for awhile)
  * Several server side errors happened that required restarts of the training
* Test run 1 (ID1-ID27)
  * puct = 1.2(?)
  * ID1 trained from 10K steps of random games
  * Several server side errors happened that required restarts of the training
* 2018-06-07: lc0.exe is officially ready for GPU use in match play (e.g. playing vs other engines, doing game analysis, etc). Testing of the client for self play games is underway [here](http://testserver.lczero.org), but there are still bugs being worked on. In the meantime most users should continue using the old client + lczero.exe (especially CPU users, lc0 CPU support coming soon™). 

