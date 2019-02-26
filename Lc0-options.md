# Lc0 options

*Short flag:* **-h**\
*Long flag:* **--help**\
*Description:* Show help and exit.

*Short flag:* **-w**\
*Long flag:* **--weights**\
*UCI option:* **WeightsFile**\
*Default value:*  &lt;autodiscover&gt;\
*Description:* Path from which to load network weights.
Setting it to &lt;autodiscover&gt; makes it search in ./ and ./weights/ subdirectories for the latest (by file date) file which looks like weights.

*Short flag:* **-b**\
*Long flag:* **--backend**\
*UCI option:* **Backend**\
*Default value:*  cudnn  \
*Allowed values:*  cudnn,cudnn-fp16,opencl,blas,check,random,roundrobin,multiplexing,demux\
*Description:* Neural network computational backend to use.

*Short flag:* **-o**\
*Long flag:* **--backend-opts**\
*UCI option:* **BackendOptions**\
*Description:* Parameters of neural network backend. Exact parameters differ per backend.

*Short flag:* **-t**\
*Long flag:* **--threads**\
*UCI option:* **Threads**\
*Default value:*  2  \
*Minimum value:*  1  \
*Maximum value:*  128\
*Description:* Number of (CPU) worker threads to use.

*Long flag:* **--nncache**\
*UCI option:* **NNCacheSize**\
*Default value:*  200000  \
*Minimum value:*  0  \
*Maximum value:*  999999999\
*Description:* Number of positions to store in a memory cache. A large cache can speed up searching, but takes memory.

## Search options
*Long flag:* **--minibatch-size**\
*UCI option:* **MinibatchSize**\
*Default value:*  256  \
*Minimum value:*  1  \
*Maximum value:*  1024\
*Description:* How many positions the engine tries to batch together for parallel NN computation. Larger batches may reduce strength a bit, especially with a small number of playouts.

*Long flag:* **--max-prefetch**\
*UCI option:* **MaxPrefetch**\
*Default value:*  32  \
*Minimum value:*  0  \
*Maximum value:*  1024\
*Description:* When the engine cannot gather a large enough batch for immediate use, try to prefetch up to X positions which are likely to be useful soon, and put them into cache.

*Long flag:* **--cpuct**\
*UCI option:* **CPuct**\
*Default value:*  3.00  \
*Minimum value:*  0.00  \
*Maximum value:*  100.00\
*Description:* cpuct\_init constant from "UCT search" algorithm. Higher values promote more exploration/wider search, lower values promote more confidence/deeper search.

*Long flag:* **--cpuct-base**\
*UCI option:* **CPuctBase**\
*Default value:*  19652.00  \
*Minimum value:*  1.00  \
*Maximum value:*  1000000000.00\
*Description:* cpuct\_base constant from "UCT search" algorithm. Lower value means higher growth of Cpuct as number of node visits grows.

*Long flag:* **--cpuct-factor**\
*UCI option:* **CPuctFactor**\
*Default value:*  2.00  \
*Minimum value:*  0.00  \
*Maximum value:*  1000.00\
*Description:* Multiplier for the cpuct growth formula.

*Long flag:* **--temperature**\
*UCI option:* **Temperature**\
*Default value:*  0.00  \
*Minimum value:*  0.00  \
*Maximum value:*  100.00\
*Description:* Tau value from softmax formula for the first move. If equal to 0, the engine picks the best move to make. Larger values increase randomness while making the move.

*Long flag:* **--tempdecay-moves**\
*UCI option:* **TempDecayMoves**\
*Default value:*  0  \
*Minimum value:*  0  \
*Maximum value:*  100\
*Description:* Reduce temperature for every move from the game start to this number of moves, decreasing linearly from initial temperature to 0. A value of 0 disables tempdecay.

*Long flag:* **--temp-cutoff-move**\
*UCI option:* **TempCutoffMove**\
*Default value:*  0  \
*Minimum value:*  0  \
*Maximum value:*  1000\
*Description:* Move number, starting from which endgame temperature is used rather than initial temperature. Setting it to 0 disables cutoff.

*Long flag:* **--temp-endgame**\
*UCI option:* **TempEndgame**\
*Default value:*  0.00  \
*Minimum value:*  0.00  \
*Maximum value:*  100.00\
*Description:* Temperature used during endgame (starting from cutoff move). Endgame temperature doesn't decay.

*Long flag:* **--temp-value-cutoff**\
*UCI option:* **TempValueCutoff**\
*Default value:*  100.00  \
*Minimum value:*  0.00  \
*Maximum value:*  100.00\
*Description:* When move is selected using temperature, bad moves (with win probability less than X than the best move) are not considered at all.

*Long flag:* **--temp-visit-offset**\
*UCI option:* **TempVisitOffset**\
*Default value:*  0.00  \
*Minimum value:*  \-1.00  \
*Maximum value:*  1000.00\
*Description:* Reduces visits by this value when picking a move with a temperature. When the offset is less than number of visits for a particular move, that move is not picked at all.

*Short flag:* **-n**\
*Long flag:* **--noise**\
*UCI option:* **DirichletNoise**\
*Default value:*  false\
*Description:* Add Dirichlet noise to root node prior probabilities. This allows the engine to discover new ideas during training by exploring moves which are known to be bad. Not normally used during play.

*Long flag:* **--verbose-move-stats**\
*UCI option:* **VerboseMoveStats**\
*Default value:*  false\
*Description:* Display Q, V, N, U and P values of every move candidate after each move.

*Long flag:* **--smart-pruning-factor**\
*UCI option:* **SmartPruningFactor**\
*Default value:*  1.33  \
*Minimum value:*  0.00  \
*Maximum value:*  10.00\
*Description:* Do not spend time on the moves which cannot become bestmove given the remaining time to search. When no other move can overtake the current best, the search stops, saving the time. Values greater than 1 stop less promising moves from being considered even earlier. Values less than 1 causes hopeless moves to still have some attention. When set to 0, smart pruning is deactivated.

*Long flag:* **--fpu-strategy**\
*UCI option:* **FpuStrategy**\
*Default value:*  reduction  \
*Allowed values:*  reduction,absolute\
*Description:* How is an eval of unvisited node determined. "reduction" subtracts \-\-fpu\-reduction value from the parent eval. "absolute" sets eval of unvisited nodes to the value specified in \-\-fpu\-value.

*Long flag:* **--fpu-reduction**\
*UCI option:* **FpuReduction**\
*Default value:*  1.20  \
*Minimum value:*  \-100.00  \
*Maximum value:*  100.00\
*Description:* "First Play Urgency" reduction (used when FPU strategy is "reduction"). Normally when a move has no visits, it's eval is assumed to be equal to parent's eval. With non\-zero FPU reduction, eval of unvisited move is decreased by that value, discouraging visits of unvisited moves, and saving those visits for (hopefully) more promising moves.

*Long flag:* **--fpu-value**\
*UCI option:* **FpuValue**\
*Default value:*  \-1.00  \
*Minimum value:*  \-1.00  \
*Maximum value:*  1.00\
*Description:* "First Play Urgency" value. When FPU strategy is "absolute", value of unvisited node is assumed to be equal to this value, and does not depend on parent eval.

*Long flag:* **--cache-history-length**\
*UCI option:* **CacheHistoryLength**\
*Default value:*  0  \
*Minimum value:*  0  \
*Maximum value:*  7\
*Description:* Length of history, in half\-moves, to include into the cache key. When this value is less than history that NN uses to eval a position, it's possble that the search will use eval of the same position with different history taken from cache.

*Long flag:* **--policy-softmax-temp**\
*UCI option:* **PolicyTemperature**\
*Default value:*  2.20  \
*Minimum value:*  0.10  \
*Maximum value:*  10.00\
*Description:* Policy softmax temperature. Higher values make priors of move candidates closer to each other, widening the search.

*Long flag:* **--max-collision-events**\
*UCI option:* **MaxCollisionEvents**\
*Default value:*  32  \
*Minimum value:*  1  \
*Maximum value:*  1024\
*Description:* Allowed node collision events, per batch.

*Long flag:* **--max-collision-visits**\
*UCI option:* **MaxCollisionVisits**\
*Default value:*  9999  \
*Minimum value:*  1  \
*Maximum value:*  1000000\
*Description:* Total allowed node collision visits, per batch.

*Long flag:* **--out-of-order-eval**\
*UCI option:* **OutOfOrderEval**\
*Default value:*  true\
*Description:* During the gathering of a batch for NN to eval, if position happens to be in the cache or is terminal, evaluate it right away without sending the batch to the NN. When off, this may only happen with the very first node of a batch; when on, this can happen with any node.

*Long flag:* **--syzygy-fast-play**\
*UCI option:* **SyzygyFastPlay**\
*Default value:*  true\
*Description:* With DTZ tablebase files, only allow the network pick from winning moves that have shortest DTZ to play faster (but not necessarily optimally).

*Long flag:* **--multipv**\
*UCI option:* **MultiPV**\
*Default value:*  1  \
*Minimum value:*  1  \
*Maximum value:*  500\
*Description:* Number of game play lines (principal variations) to show in UCI info output.

*Long flag:* **--score-type**\
*UCI option:* **ScoreType**\
*Default value:*  centipawn  \
*Allowed values:*  centipawn,win\_percentage,Q\
*Description:* What to display as score. Either centipawns (the UCI default), win percentage or Q (the actual internal score) multiplied by 100.

*Long flag:* **--history-fill**\
*UCI option:* **HistoryFill**\
*Default value:*  fen\_only  \
*Allowed values:*  no,fen\_only,always\
*Description:* Neural network uses 7 previous board positions in addition to the current one. During the first moves of the game such historical positions don't exist, but they can be synthesized. This parameter defines when to synthesize them (always, never, or only at non\-standard fen position).

*Long flag:* **--kldgain-average-interval**\
*UCI option:* **KLDGainAverageInterval**\
*Default value:*  100  \
*Minimum value:*  1  \
*Maximum value:*  10000000\
*Description:* Used to decide how frequently to evaluate the average KLDGainPerNode to check the MinimumKLDGainPerNode, if specified.

*Long flag:* **--minimum-kldgain-per-node**\
*UCI option:* **MinimumKLDGainPerNode**\
*Default value:*  0.00  \
*Minimum value:*  0.00  \
*Maximum value:*  1.00\
*Description:* If greater than 0 search will abort unless the last KLDGainAverageInterval nodes have an average gain per node of at least this much.

## Engine options
*Long flag:* **--slowmover**\
*UCI option:* **Slowmover**\
*Default value:*  1.00  \
*Minimum value:*  0.00  \
*Maximum value:*  100.00\
*Description:* Budgeted time for a move is multiplied by this value, causing the engine to spend more time (if value is greater than 1) or less time (if the value is less than 1).

*Long flag:* **--move-overhead**\
*UCI option:* **MoveOverheadMs**\
*Default value:*  200  \
*Minimum value:*  0  \
*Maximum value:*  100000000\
*Description:* Amount of time, in milliseconds, that the engine subtracts from it's total available time (to compensate for slow connection, interprocess communication, etc).

*Short flag:* **-s**\
*Long flag:* **--syzygy-paths**\
*UCI option:* **SyzygyPath**\
*Description:* List of Syzygy tablebase directories, list entries separated by system separator (";" for Windows, "\:" for Linux).

*Long flag:* **--ponder**\
*UCI option:* **Ponder**\
*Default value:*  true\
*Description:* This option is ignored. Here to please chess GUIs.

*Long flag:* **--immediate-time-use**\
*UCI option:* **ImmediateTimeUse**\
*Default value:*  1.00  \
*Minimum value:*  0.00  \
*Maximum value:*  1.00\
*Description:* Fraction of time saved by smart pruning, which is added to the budget to the next move rather than to the entire game. When 1, all saved time is added to the next move's budget; when 0, saved time is distributed among all future moves.

*Long flag:* **--ramlimit-mb**\
*UCI option:* **RamLimitMb**\
*Default value:*  0  \
*Minimum value:*  0  \
*Maximum value:*  100000000\
*Description:* Maximum memory usage for the engine, in megabytes. The estimation is very rough, and can be off by a lot. For example, multiple visits to a terminal node counted several times, and the estimation assumes that all positions have 30 possible moves. When set to 0, no RAM limit is enforced.

*Short flag:* **-c**\
*Long flag:* **--config**\
*UCI option:* **ConfigFile**\
*Default value:*  lc0.config\
*Description:* Path to a configuration file. The format of the file is one command line parameter per line, e.g.\:
\-\-weights=/path/to/weights

*Short flag:* **-l**\
*Long flag:* **--logfile**\
*UCI option:* **LogFile**\
*Description:* Write log to that file. Special value &lt;stderr&gt; to output the log to the console.

## Selfplay options
*Long flag:* **--share-trees**\
*UCI option:* **ShareTrees**\
*Default value:*  true\
*Description:* When on, game tree is shared for two players; when off, each side has a separate tree.

*Long flag:* **--games**\
*UCI option:* **Games**\
*Default value:*  \-1  \
*Minimum value:*  \-1  \
*Maximum value:*  999999\
*Description:* Number of games to play.

*Long flag:* **--parallelism**\
*UCI option:* **Parallelism**\
*Default value:*  8  \
*Minimum value:*  1  \
*Maximum value:*  256\
*Description:* Number of games to play in parallel.

*Long flag:* **--playouts**\
*UCI option:* **Playouts**\
*Default value:*  \-1  \
*Minimum value:*  \-1  \
*Maximum value:*  999999999\
*Description:* Number of playouts per move to search.

*Long flag:* **--visits**\
*UCI option:* **Visits**\
*Default value:*  \-1  \
*Minimum value:*  \-1  \
*Maximum value:*  999999999\
*Description:* Number of visits per move to search.

*Long flag:* **--movetime**\
*UCI option:* **MoveTime**\
*Default value:*  \-1  \
*Minimum value:*  \-1  \
*Maximum value:*  999999999\
*Description:* Time per move, in milliseconds.

*Long flag:* **--training**\
*UCI option:* **Training**\
*Default value:*  false\
*Description:* Enables writing training data. The training data is stored into a temporary subdirectory that the engine creates.

*Long flag:* **--verbose-thinking**\
*UCI option:* **VerboseThinking**\
*Default value:*  false\
*Description:* Show verbose thinking messages.

*Long flag:* **--resign-playthrough**\
*UCI option:* **ResignPlaythrough**\
*Default value:*  0.00  \
*Minimum value:*  0.00  \
*Maximum value:*  100.00\
*Description:* The percentage of games which ignore resign.

*Long flag:* **--reuse-tree**\
*UCI option:* **ReuseTree**\
*Default value:*  false\
*Description:* Reuse the search tree between moves.

*Long flag:* **--resign-wdlstyle**\
*UCI option:* **ResignWDLStyle**\
*Default value:*  false\
*Description:* If set, resign percentage applies to any output state being above 100% minus the percentage instead of winrate being below.

*Long flag:* **--resign-percentage**\
*UCI option:* **ResignPercentage**\
*Default value:*  0.00  \
*Minimum value:*  0.00  \
*Maximum value:*  100.00\
*Description:* Resign when win percentage drops below specified value.

*Long flag:* **--resign-earliest-move**\
*UCI option:* **ResignEarliestMove**\
*Default value:*  0  \
*Minimum value:*  0  \
*Maximum value:*  1000\
*Description:* Earliest move that resign is allowed.

*Long flag:* **--interactive**\
*Default value:*  false\
*Description:* Run in interactive mode with UCI\-like interface.

## Benchmark options
*Long flag:* **--nodes**\
*Default value:*  \-1  \
*Minimum value:*  \-1  \
*Maximum value:*  999999999\
*Description:* Number of nodes to run as a benchmark.

*Long flag:* **--movetime**\
*Default value:*  10000  \
*Minimum value:*  \-1  \
*Maximum value:*  999999999\
*Description:* Benchmark time allocation, in milliseconds.

*Long flag:* **--fen**\
*Default value:*  rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq \- 0 1\
*Description:* Benchmark initial position FEN.
