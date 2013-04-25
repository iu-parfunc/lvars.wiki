Welcome to the lvars wiki!

Meeting notes, [2013.04.25]
---------------------------

 * Update on Haskell concurrent data structures
   "Ticketed CAS" works [https://github.com/rrnewton/haskell-lockfree-queue/blob/master/AtomicPrimops/Data/Atomics.hs](and is available).

Here's an example of a complete picture:

 * Core parallel scheduler (LVar implementation)
 * Concurrent bag implementation (possibly reagent-ified?)
 * Reagents implementation / storing waitlists?

