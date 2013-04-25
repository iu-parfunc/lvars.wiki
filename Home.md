Welcome to the lvars wiki!

Meeting notes, [2013.04.25]
===========================

 * Update on Haskell concurrent data structures
   "Ticketed CAS" works [https://github.com/rrnewton/haskell-lockfree-queue/blob/master/AtomicPrimops/Data/Atomics.hs](and is available).

Here's an example of a complete picture:

 * Core parallel scheduler (LVar implementation)
 * Concurrent bag implementation (possibly reagent-ified?)
 * Reagents implementation / storing waitlists?


Quiesce discussion
------------------

"Too much freedom about who can write to an LVar"

 * Aaron's proposal: rather than quiesce, expose primitives
   for particular patterns -- i.e. the self-feeding work-lattice.
   (The output of the callback is put back to the same, implicit, LVar.)

 * Problems with finish/async.  Ambiguity re: who is spawning 
   work (just forks or also puts).


Progress on ivars + unification vs. LVars
-----------------------------------------

