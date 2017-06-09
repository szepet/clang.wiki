Added a simple matcher expression to identify loops (currently only forStmt) which worth considering complete unrolling. Right now the nested loops are handled in a very conservative way so whenever an outer loop is unrolled the inner loop's are still able to trigger the BlockVisit counter.

The unrolled forStmts right now are the following ones:

`  for ((int) i = 0; i < 100; ++i) {
        // No references to ‘i’.
      }`

However our idea is to have the next statements true about the body of the loop:
- Body doesn’t mutate or escape ‘i’.
- References to ‘i’ didn’t escape before the loop.
- No weird goto's allowed.

The number of current matches on various projects:
- xerces - 8 (2*4)
- bitcoin - 41
- curl - 4 (2*2)

Technical questions:
- is it correct to identify the CFG block of the loops by the implemented RecursiveASTVisitor?
- are the matcher statements OK to have the defining rules?
- How to evaluate an SVal or get a trivially known expressions value? Eg.: `int k = 2; k` If I match the variable k then how to get its value (which is trivially 2 and the analyzer should have know this in form of some constraints I suppose)
