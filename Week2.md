# Statistics:

## Curl

### Without unrolling

* 52740 AnalysisConsumer - The # of basic blocks in the analyzed functions.
* 1237 AnalysisConsumer - The # of functions and blocks analyzed (as top level with inlining turned on).
* 14161 AnalysisConsumer - The # of functions at top level.
* 57.9127684807 AnalysisConsumer - The % of reachable basic blocks.
* 2244 AnalysisConsumer - The maximum number of basic blocks in a function.
* 15858 CoreEngine       - The # of paths explored by the analyzer.
* 24774309 CoreEngine       - The # of steps executed.
* 185931 ExprEngine       - The # of aborted paths due to reaching the maximum block count in a top level function
* 4785393 ExprEngine       - The # of times RemoveDeadBindings is called
* 58665 ExprEngine       - The # of times we inlined a call
* 244 ExprEngine       - The # of times we re-evaluated a call without inlining
* 0 LoopUnrolling    - The # of times a loop has got completely unrolled

### With unrolling
* 52740 AnalysisConsumer - The # of basic blocks in the analyzed functions.
* 1237 AnalysisConsumer - The # of functions and blocks analyzed (as top level with inlining turned on).
* 14161 AnalysisConsumer - The # of functions at top level.
* 58.0300162845 AnalysisConsumer - The % of reachable basic blocks.
* 2244 AnalysisConsumer - The maximum number of basic blocks in a function.
* 15840 CoreEngine       - The # of paths explored by the analyzer.
* 24978985 CoreEngine       - The # of steps executed.
* 189191 ExprEngine       - The # of aborted paths due to reaching the maximum block count in a top level function
* 4816109 ExprEngine       - The # of times RemoveDeadBindings is called
* 60284 ExprEngine       - The # of times we inlined a call
* 226 ExprEngine       - The # of times we re-evaluated a call without inlining
* 310 LoopUnrolling    - The # of times a loop has got completely unrolled


## Xerces-3.1.4 

### Without unrolling

* 150082 AnalysisConsumer - The # of basic blocks in the analyzed functions.
* 7368 AnalysisConsumer - The # of functions and blocks analyzed (as top level with inlining turned on).
* 255521 AnalysisConsumer - The # of functions at top level.
* 79.8058056248 AnalysisConsumer - The % of reachable basic blocks.
* 237 AnalysisConsumer - The maximum number of basic blocks in a function.
* 235938 CoreEngine       - The # of paths explored by the analyzer.
* 81723427 CoreEngine       - The # of steps executed.
* 308983 ExprEngine       - The # of aborted paths due to reaching the maximum block count in a top level function
* 18566700 ExprEngine       - The # of times RemoveDeadBindings is called
* 1989932 ExprEngine       - The # of times we inlined a call
* 3706 ExprEngine       - The # of times we re-evaluated a call without inlining
* 0 LoopUnrolling    - The # of times a loop has got completely unrolled

### With unrolling
* 150072 AnalysisConsumer - The # of basic blocks in the analyzed functions.
* 7372 AnalysisConsumer - The # of functions and blocks analyzed (as top level with inlining turned on).
* 255521 AnalysisConsumer - The # of functions at top level.
* 79.703009735 AnalysisConsumer - The % of reachable basic blocks.
* 237 AnalysisConsumer - The maximum number of basic blocks in a function.
* 235822 CoreEngine       - The # of paths explored by the analyzer.
* 83138767 CoreEngine       - The # of steps executed.
* 308023 ExprEngine       - The # of aborted paths due to reaching the maximum block count in a top level function
* 18913762 ExprEngine       - The # of times RemoveDeadBindings is called
* 2007188 ExprEngine       - The # of times we inlined a call
* 3660 ExprEngine       - The # of times we re-evaluated a call without inlining
* 254 LoopUnrolling    - The # of times a loop has got completely unrolled

# Questions

* FunctionCalls inside an unrolled loop? Should they be inlined and how to implement? (Right now: their CFGBlocks added to the state)
* Empty blocks in a CFG of a loop. Right now skipping the check of empty blocks visitnum.
* Extend the pattern and allow to have integer variables as bound if their values is known. How to get this information in the processCFGBlockEntrance function? Proposed solution: Refactor this into checker.
