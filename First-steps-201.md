Added a simple matcher expression to identify loops (currently only forStmt) which worth considering complete unrolling. Right now the nested loops are handled in a very conservative way so whenever an outer loop is unrolled the inner loop's are still able to trigger the BlockVisit counter.


Technical questions:
- is it correct to identify the for loop's CFG block by the implemented RecursiveASTVisitor?
- 