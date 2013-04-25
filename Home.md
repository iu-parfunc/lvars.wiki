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

 * Nasty problem with quiesce.  It exposes "thread identity", in that,
   if you split a task via an additional fork, the semantics of the 
   program change (NOT true with transitive dependence tracking a la 
   finish/async).

 * Aaron's proposal: rather than quiesce, expose primitives
   for particular patterns -- i.e. the self-feeding work-lattice.
   (The output of the callback is put back to the same, implicit, LVar.)

 * One goal: provide "low level" quiesce, build something like finish/async 
   on top.
 * Problems with finish/async.  Ambiguity re: who is spawning 
   work (just forks or also puts).

 * Other ways to control the scope of a pointer:


Progress on ivars + unification vs. LVars
-----------------------------------------
