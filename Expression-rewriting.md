Starling2 uses [egg](https://egraphs-good.github.io) to perform expression simplification.  This has the following eventual goals:

- optimising away control-flow branches as much as possible before turning them into verification conditions;
- performing as much of the burden of verification condition generation in Starling as possible before handing over to external provers;
- handling iterated _and_ non-iterated view expression expansion uniformly, by performing the construction of view subtractions as expressions and attempting to simplify later;
- ensuring that this (and other) critical simplification and rewrite stages are based on existing, proven, performant theory instead of ad-hoc internal transformations;
- allowing, eventually, more explanation as to how Starling reduced a program to verification conditions.

At time of writing, the simplifier is heavily based on `egg` sample code (with the licence ramifications that entails); hopefully this will become more sophisticated as we add more analysis.

# Using the expression simplifier outside of a proof

The `simplify-expr` subcommand takes as an argument a PVC expression and emits the expression simplifier's best attempt to simplify it.

Since the expression has no variable or typing information, the simplifier just assumes that everything is well-typed.  For instance, it will often reduce `x = true` to just `x` on the assumption that `x` is a `Boolean`.