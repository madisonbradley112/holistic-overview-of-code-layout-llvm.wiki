From the aggressive inlining paper: don't inline same hot code into callers that execute temporally close together because it can cause pointless cache bloat.

The current function reordering pass is unaware of how the final layout may lead to frequent conflict misses in the cache.