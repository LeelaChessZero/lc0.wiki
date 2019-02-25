# List of Lc0 options

*Short flag:* -w<br/>
*Long flag:* --weights<br/>
*UCI option:* WeightsFile<br/>
*Default value:*  \<autodiscover\><br/>
*Description:* Path from which to load network weights.
Setting it to \<autodiscover\> makes it search in ./ and ./weights/ subdirectories for the latest (by file date) file which looks like weights.

*Short flag:* -b<br/>
*Long flag:* --backend<br/>
*UCI option:* Backend<br/>
*Default value:*  cudnn<br/>
*Allowed values:* cudnn,cudnn-fp16,opencl,blas,check,random,roundrobin,multiplexing,demux<br/>
*Description:* Neural network computational backend to use.

*Short flag:* -o<br/>
*Long flag:* --backend-opts<br/>
*UCI option:* BackendOptions<br/>
*Description:* Parameters of neural network backend. Exact parameters differ per backend.

*Short flag:* -t<br/>
*Long flag:* --threads<br/>
*UCI option:* Threads<br/>
*Default value:*  2  <br/>
*Minimum value:*  1  <br/>
*Maximum value:*  128<br/>
*Description:* Number of (CPU) worker threads to use.

*Long flag:* --nncache<br/>
*UCI option:* NNCacheSize<br/>
*Default value:*  200000  <br/>
*Minimum value:*  0  <br/>
*Maximum value:*  999999999<br/>
*Description:* Number of positions to store in a memory cache. A large cache can speed up searching, but takes memory.

**Search options**<br/>
*Long flag:* --minibatch-size<br/>
*UCI option:* MinibatchSize<br/>
*Default value:*  256  <br/>
*Minimum value:*  1  <br/>
*Maximum value:*  1024<br/>
*Description:* How many positions the engine tries to batch together for parallel NN computation. Larger batches may reduce strength a bit, especially with a small number of playouts.

*Long flag:* --max-prefetch<br/>
*UCI option:* MaxPrefetch<br/>
*Default value:*  32  <br/>
*Minimum value:*  0  <br/>
*Maximum value:*  1024<br/>
*Description:* When the engine cannot gather a large enough batch for immediate use, try to prefetch up to X positions which are likely to be useful soon, and put them into cache.

*Long flag:* --cpuct<br/>
*UCI option:* CPuct<br/>
*Default value:*  3.00  <br/>
*Minimum value:*  0.00  <br/>
*Maximum value:*  100.00<br/>
*Description:* cpuct_init constant from "UCT search" algorithm. Higher values promote more exploration/wider search, lower values promote more confidence/deeper search.

*Long flag:* --cpuct-base<br/>
*UCI option:* CPuctBase<br/>
*Default value:*  19652.00  <br/>
*Minimum value:*  1.00  <br/>
*Maximum value:*  1000000000.00<br/>
*Description:* cpuct_base constant from "UCT search" algorithm. Lower value means higher growth of Cpuct as number of node visits grows.

*Long flag:* --cpuct-factor<br/>
*UCI option:* CPuctFactor<br/>
*Default value:*  2.00  <br/>
*Minimum value:*  0.00  <br/>
*Maximum value:*  1000.00<br/>
*Description:* Multiplier for the cpuct growth formula.

*Long flag:* --temperature<br/>
*UCI option:* Temperature<br/>
*Default value:*  0.00  <br/>
*Minimum value:*  0.00  <br/>
*Maximum value:*  100.00<br/>
*Description:* Tau value from softmax formula for the first move. If equal to 0, the engine picks the best move to make. Larger values increase randomness while making the move.

*Long flag:* --tempdecay-moves<br/>
*UCI option:* TempDecayMoves<br/>
*Default value:*  0  <br/>
*Minimum value:*  0  <br/>
*Maximum value:*  100<br/>
*Description:* Reduce temperature for every move from the game start to this number of moves, decreasing linearly from initial temperature to 0. A value of 0 disables tempdecay.

*Long flag:* --temp-cutoff-move<br/>
*UCI option:* TempCutoffMove<br/>
*Default value:*  0  <br/>
*Minimum value:*  0  <br/>
*Maximum value:*  1000<br/>
*Description:* Move number, starting from which endgame temperature is used rather than initial temperature. Setting it to 0 disables cutoff.

*Long flag:* --temp-endgame<br/>
*UCI option:* TempEndgame<br/>
*Default value:*  0.00  <br/>
*Minimum value:*  0.00  <br/>
*Maximum value:*  100.00<br/>
*Description:* Temperature used during endgame (starting from cutoff move). Endgame temperature doesn't decay.

*Long flag:* --temp-value-cutoff<br/>
*UCI option:* TempValueCutoff<br/>
*Default value:*  100.00  <br/>
*Minimum value:*  0.00  <br/>
*Maximum value:*  100.00<br/>
*Description:* When move is selected using temperature, bad moves (with win probability less than X than the best move) are not considered at all.

*Long flag:* --temp-visit-offset<br/>
*UCI option:* TempVisitOffset<br/>
*Default value:*  0.00  <br/>
*Minimum value:*  -1.00  <br/>
*Maximum value:*  1000.00<br/>
*Description:* Reduces visits by this value when picking a move with a temperature. When the offset is less than number of visits for a particular move, that move is not picked at all.

*Short flag:* -n<br/>
*Long flag:* --noise<br/>
*UCI option:* DirichletNoise<br/>
*Default value:*  false<br/>
*Description:* Add Dirichlet noise to root node prior probabilities. This allows the engine to discover new ideas during training by exploring moves which are known to be bad. Not normally used during play.

*Long flag:* --verbose-move-stats<br/>
*UCI option:* VerboseMoveStats<br/>
*Default value:*  false<br/>
*Description:* Display Q, V, N, U and P values of every move candidate after each move.

*Long flag:* --smart-pruning-factor<br/>
*UCI option:* SmartPruningFactor<br/>
*Default value:*  1.33  <br/>
*Minimum value:*  0.00  <br/>
*Maximum value:*  10.00<br/>
*Description:* Do not spend time on the moves which cannot become bestmove given the remaining time to search. When no other move can overtake the current best, the search stops, saving the time. Values greater than 1 stop less promising moves from being considered even earlier. Values less than 1 causes hopeless moves to still have some attention. When set to 0, smart pruning is deactivated.

*Long flag:* --fpu-strategy<br/>
*UCI option:* FpuStrategy<br/>
*Default value:*  reduction<br/>
*Allowed values:* reduction,absolute<br/>
*Description:* How is an eval of unvisited node determined. "reduction" subtracts --fpu-reduction value from the parent eval. "absolute" sets eval of unvisited nodes to the value specified in --fpu-value.

*Long flag:* --fpu-reduction<br/>
*UCI option:* FpuReduction<br/>
*Default value:*  1.20  <br/>
*Minimum value:*  -100.00  <br/>
*Maximum value:*  100.00<br/>
*Description:* "First Play Urgency" reduction (used when FPU strategy is "reduction"). Normally when a move has no visits, it's eval is assumed to be equal to parent's eval. With non-zero FPU reduction, eval of unvisited move is decreased by that value, discouraging visits of unvisited moves, and saving those visits for (hopefully) more promising moves.

*Long flag:* --fpu-value<br/>
*UCI option:* FpuValue<br/>
*Default value:*  -1.00  <br/>
*Minimum value:*  -1.00  <br/>
*Maximum value:*  1.00<br/>
*Description:* "First Play Urgency" value. When FPU strategy is "absolute", value of unvisited node is assumed to be equal to this value, and does not depend on parent eval.

*Long flag:* --cache-history-length<br/>
*UCI option:* CacheHistoryLength<br/>
*Default value:*  0  <br/>
*Minimum value:*  0  <br/>
*Maximum value:*  7<br/>
*Description:* Length of history, in half-moves, to include into the cache key. When this value is less than history that NN uses to eval a position, it's possble that the search will use eval of the same position with different history taken from cache.

*Long flag:* --policy-softmax-temp<br/>
*UCI option:* PolicyTemperature<br/>
*Default value:*  2.20  <br/>
*Minimum value:*  0.10  <br/>
*Maximum value:*  10.00<br/>
*Description:* Policy softmax temperature. Higher values make priors of move candidates closer to each other, widening the search.

*Long flag:* --max-collision-events<br/>
*UCI option:* MaxCollisionEvents<br/>
*Default value:*  32  <br/>
*Minimum value:*  1  <br/>
*Maximum value:*  1024<br/>
*Description:* Allowed node collision events, per batch.

*Long flag:* --max-collision-visits<br/>
*UCI option:* MaxCollisionVisits<br/>
*Default value:*  9999  <br/>
*Minimum value:*  1  <br/>
*Maximum value:*  1000000<br/>
*Description:* Total allowed node collision visits, per batch.

*Long flag:* --out-of-order-eval<br/>
*UCI option:* OutOfOrderEval<br/>
*Default value:*  true<br/>
*Description:* During the gathering of a batch for NN to eval, if position happens to be in the cache or is terminal, evaluate it right away without sending the batch to the NN. When off, this may only happen with the very first node of a batch; when on, this can happen with any node.

*Long flag:* --syzygy-fast-play<br/>
*UCI option:* SyzygyFastPlay<br/>
*Default value:*  true<br/>
*Description:* With DTZ tablebase files, only allow the network pick from winning moves that have shortest DTZ to play faster (but not necessarily optimally).

*Long flag:* --multipv<br/>
*UCI option:* MultiPV<br/>
*Default value:*  1  <br/>
*Minimum value:*  1  <br/>
*Maximum value:*  500<br/>
*Description:* Number of game play lines (principal variations) to show in UCI info output.

*Long flag:* --score-type<br/>
*UCI option:* ScoreType<br/>
*Default value:*  centipawn  <br/>
*Allowed values:* centipawn,win_percentage,Q<br/>
*Description:* What to display as score. Either centipawns (the UCI default), win percentage or Q (the actual internal score) multiplied by 100.

*Long flag:* --history-fill<br/>
*UCI option:* HistoryFill<br/>
*Default value:*  fen_only  <br/>
*Allowed values:* no,fen_only,always<br/>
*Description:* Neural network uses 7 previous board positions in addition to the current one. During the first moves of the game such historical positions don't exist, but they can be synthesized. This parameter defines when to synthesize them (always, never, or only at non-standard fen position).

*Long flag:* --kldgain-average-interval<br/>
*UCI option:* KLDGainAverageInterval<br/>
*Default value:*  100  <br/>
*Minimum value:*  1  <br/>
*Maximum value:*  10000000<br/>
*Description:* Used to decide how frequently to evaluate the average KLDGainPerNode to check the MinimumKLDGainPerNode, if specified.

*Long flag:* --minimum-kldgain-per-node<br/>
*UCI option:* MinimumKLDGainPerNode<br/>
*Default value:*  0.00  <br/>
*Minimum value:*  0.00  <br/>
*Maximum value:*  1.00<br/>
*Description:* If greater than 0 search will abort unless the last KLDGainAverageInterval nodes have an average gain per node of at least this much.

**Engine options**<br/>
*Long flag:* --slowmover<br/>
*UCI option:* Slowmover<br/>
*Default value:*  1.00  <br/>
*Minimum value:*  0.00  <br/>
*Maximum value:*  100.00<br/>
*Description:* Budgeted time for a move is multiplied by this value, causing the engine to spend more time (if value is greater than 1) or less time (if the value is less than 1).

*Long flag:* --move-overhead<br/>
*UCI option:* MoveOverheadMs<br/>
*Default value:*  200  <br/>
*Minimum value:*  0  <br/>
*Maximum value:*  100000000<br/>
*Description:* Amount of time, in milliseconds, that the engine subtracts from it's total available time (to compensate for slow connection, interprocess communication, etc).

*Short flag:* -s<br/>
*Long flag:* --syzygy-paths<br/>
*UCI option:* SyzygyPath<br/>
*Description:* List of Syzygy tablebase directories, list entries separated by system separator (";" for Windows, ":" for Linux).

*Long flag:* --ponder<br/>
*UCI option:* Ponder<br/>
*Default value:*  true<br/>
*Description:* This option is ignored. Here to please chess GUIs.

*Long flag:* --immediate-time-use<br/>
*UCI option:* ImmediateTimeUse<br/>
*Default value:*  1.00  <br/>
*Minimum value:*  0.00  <br/>
*Maximum value:*  1.00<br/>
*Description:* Fraction of time saved by smart pruning, which is added to the budget to the next move rather than to the entire game. When 1, all saved time is added to the next move's budget; when 0, saved time is distributed among all future moves.

*Long flag:* --ramlimit-mb<br/>
*UCI option:* RamLimitMb<br/>
*Default value:*  0  <br/>
*Minimum value:*  0  <br/>
*Maximum value:*  100000000<br/>
*Description:* Maximum memory usage for the engine, in megabytes. The estimation is very rough, and can be off by a lot. For example, multiple visits to a terminal node counted several times, and the estimation assumes that all positions have 30 possible moves. When set to 0, no RAM limit is enforced.

*Short flag:* -c<br/>
*Long flag:* --config<br/>
*UCI option:* ConfigFile<br/>
*Default value:*  lc0.config<br/>
*Description:* Path to a configuration file. The format of the file is one command line parameter per line, e.g.:
--weights=/path/to/weights

*Short flag:* -l<br/>
*Long flag:* --logfile<br/>
*UCI option:* LogFile<br/>
*Description:* Write log to that file. Special value \<stderr\> to output the log to the console.

**Selfplay options**<br/>
*Long flag:* --share-trees<br/>
*UCI option:* ShareTrees<br/>
*Default value:*  true<br/>
*Description:* When on, game tree is shared for two players; when off, each side has a separate tree.

*Long flag:* --games<br/>
*UCI option:* Games<br/>
*Default value:*  -1  <br/>
*Minimum value:*  -1  <br/>
*Maximum value:*  999999<br/>
*Description:* Number of games to play.

*Long flag:* --parallelism<br/>
*UCI option:* Parallelism<br/>
*Default value:*  8  <br/>
*Minimum value:*  1  <br/>
*Maximum value:*  256<br/>
*Description:* Number of games to play in parallel.

*Long flag:* --playouts<br/>
*UCI option:* Playouts<br/>
*Default value:*  -1  <br/>
*Minimum value:*  -1  <br/>
*Maximum value:*  999999999<br/>
*Description:* Number of playouts per move to search.

*Long flag:* --visits<br/>
*UCI option:* Visits<br/>
*Default value:*  -1  <br/>
*Minimum value:*  -1  <br/>
*Maximum value:*  999999999<br/>
*Description:* Number of visits per move to search.

*Long flag:* --movetime<br/>
*UCI option:* MoveTime<br/>
*Default value:*  -1  <br/>
*Minimum value:*  -1  <br/>
*Maximum value:*  999999999<br/>
*Description:* Time per move, in milliseconds.

*Long flag:* --training<br/>
*UCI option:* Training<br/>
*Default value:*  false<br/>
*Description:* Enables writing training data. The training data is stored into a temporary subdirectory that the engine creates.

*Long flag:* --verbose-thinking<br/>
*UCI option:* VerboseThinking<br/>
*Default value:*  false<br/>
*Description:* Show verbose thinking messages.

*Long flag:* --resign-playthrough<br/>
*UCI option:* ResignPlaythrough<br/>
*Default value:*  0.00  <br/>
*Minimum value:*  0.00  <br/>
*Maximum value:*  100.00<br/>
*Description:* The percentage of games which ignore resign.

*Long flag:* --reuse-tree<br/>
*UCI option:* ReuseTree<br/>
*Default value:*  false<br/>
*Description:* Reuse the search tree between moves.

*Long flag:* --resign-wdlstyle<br/>
*UCI option:* ResignWDLStyle<br/>
*Default value:*  false<br/>
*Description:* If set, resign percentage applies to any output state being above 100% minus the percentage instead of winrate being below.

*Long flag:* --resign-percentage<br/>
*UCI option:* ResignPercentage<br/>
*Default value:*  0.00  <br/>
*Minimum value:*  0.00  <br/>
*Maximum value:*  100.00<br/>
*Description:* Resign when win percentage drops below specified value.

*Long flag:* --resign-earliest-move<br/>
*UCI option:* ResignEarliestMove<br/>
*Default value:*  0  <br/>
*Minimum value:*  0  <br/>
*Maximum value:*  1000<br/>
*Description:* Earliest move that resign is allowed.

*Long flag:* --interactive<br/>
*Default value:*  false<br/>
*Description:* Run in interactive mode with UCI-like interface.

**Benchmark options**<br/>
*Long flag:* --nodes<br/>
*Default value:*  -1  <br/>
*Minimum value:*  -1  <br/>
*Maximum value:*  999999999<br/>
*Description:* Number of nodes to run as a benchmark.

*Long flag:* --movetime<br/>
*Default value:*  10000  <br/>
*Minimum value:*  -1  <br/>
*Maximum value:*  999999999<br/>
*Description:* Benchmark time allocation, in milliseconds.

*Long flag:* --fen<br/>
*Default value:*  rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1<br/>
*Description:* Benchmark initial position FEN.

