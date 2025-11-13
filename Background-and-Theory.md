### Starting with theory on procedure and basic block placement, and hot-cold splitting since these appear to be the most significant code layout changers. Then a sweep of LLVMs code layout passes through different passes will be done, recording what algorithms and heuristics they use, and what other passes they depend on. Then function inlining and tail duplication/merging seem to be the next best targets for layout changes. Interactions between all 5 of the listed layout changes would be interesting to look at. 

The plan for the background section is that it should be a detailed report of all relevant theory behind the LLVM code layout passes. This will require linking many papers, as well as developer posts that explain what changes have been made to relevant passes. The intent is that this theory section is presented chronologically, starting with a detailed explanation of the Pettis-Hansen paper. When specific passes are mentioned in this section, a link to their individual page will be provided. The individual pass page will contain implementation specific details about how the algorithm is used in the pass.

After the general background and algorithms are explained, I think it is a good idea to split into multiple sections, for example having an IR-based code layout changes section, a PGO section, and a link time/ post link time section. This will provide a greater intuition for how code layout changes can be accomplished in LLVM, and the how the code layout changes differ between methods. In all sections, any pass/framework within LLVM that is related to the theory presented will be linked and expanded upon in its own section.

(The citations are currently going to be done following Wikipedia's style, including an in-text citation as well as a hyperlink.

### Introduction to Code Layout (not edited, the writing is not great)
The most important work in the field of code layout positioning was presented in the paper _Profile Guided Code Positioning_ by Karl Pettis and Robert C. Hansen. The algorithms described in this paper lay the foundations on which a significant amount of modern work, and code layout transformations within LLVM are built upon. Karl Pettis and Robert C. Hansen's foundational algorithms will be referred to as the "PH algorithms" throughout this Wiki, and will be expanded upon in a future section. [LINK THE SECTION]

(Bullet list to organize ideas roughly)
* What is code layout? 
Code layout refers to the ordering of instructions within memory for a given program. It will be shown below that the physical positions of functions, basic blocks, and even individual instructions in a program significantly impacts its execution performance.

* What is the reason for research into code layout? The main motivation for relocating code is the instruction cache access performance. (Maybe explain brief history of I-cache, citing [2]: During the 1980s, I-caches started to emerge as a way to split caches into being either Data or Instruction specific, because the time it took a processor to access either the unified cache or RAM memory was undesirable. Splitting the unified cache improves both access latency and bandwidth for cache accesses[2]). 

* How does the I-cache relate to code layout? Similar to any other cache, the I-cache is limited in size, and can only hold a subset of a program's instructions (assuming a non-trivial program size). If a certain group of instructions are frequently executed in sequence, keeping them close together in the instruction cache allows for fast instruction fetching. 

* How does the layout of the code in memory impact the I-cache performance?  Poor program locality translates directly to poor instruction cache locality. If frequently executed blocks of a program are located nearby in memory, the instruction memory hierarchy is less strained, and performs better. The PH algorithms are motivated by these frequent instruction cache misses caused by poor locality, as well as frequent TLB misses, and excessing page thrashing all caused by program execution jumping to distant locations, often across multiple pages. Overall, jumping between distant code regions is a burden on the memory hierarchy, so reordering the physical code layout can reduce a significant amount of this burden.

### 1990 - _Profile Guided Code Positioning_

* Intuition behind the PH algorithms? The intuition behind the PH algorithms is that frequently executed sections of code should be located close together in memory.

* At some point early on mention that large applications with a lot of code get the greatest performance benefits from code layout transformations due to their stress on the instruction memory hierarchy and TLB/page system [].  

* How do the PH algorithms follow the intuition? The PH paper introduces two prototypes for modifying code layout. The first prototype is a strategy for keeping procedures that have a caller-callee relationship physically close together. If one procedure calls another frequently, these two procedures should be physically close. The second prototype is related to basic block reordering. There are often segments of code that are executed very rarely sprinkled within a frequently executed segment of code. This rare segments can be moved far from the frequent segments.

## PH Procedure Positioning
How does the procedure movement algorithm work (first prototype)? The procedure positioning algorithm follows these steps:
1. Collect procedure execution frequency data by profiling the original code.
2. Build an undirected weighted call graph using the profile data. Nodes are procedures, edges are calls between procedures, weights are the frequency of function calls that occurred during profiling. Note that this graph is undirected, so the whether a node in the graph is a callee or a caller is not distinguishable.
3. Find procedures that are called by many other procedures (What is the heuristic here? what does "Many" mean?). Merge these edges into a single edge, combining their weights. (How is this actually done?) The intuition behind this is to better condense hub nodes (functions like print) that are called from many places.
4. Find edges between two procedures that form a recursive cycle in the call graph (SCC). Merge these edges into a single edge, combining their weights. The intuition for doing this is that mutually recursive functions should remain next to each other because they will always end up calling each other, so they definitely should be placed close together.
5. Find the most highly weighted edge, breaking ties arbitrarily. Coalesce the two nodes that connect the heavy edge into a single node.
6. Repeat step 5 until there are no remaining edges in the graph.
The coalesced nodes will be placed next to each other in the final code layout.



Note that when coalescing nodes where one or multiple are the results of previous coalescing, the choice of which procedures are placed next to each other is based on which procedures were most closely connected in the original call graph. For example, in the GIF below when merging nodes A,D and C,F in step 3 the final ordering of the procedures will be D,A,C,F, because A and C are connected in the original graph, so since there is a caller-callee relationship between A and C, albeit one of lesser weight, it is deemed to be a more optimal ordering than to put two potentially less related procedures together, like A and F. The example used in the GIF was adapted from the example graph in the original Petti-Hansen _Profile Guided Code Positioning_ paper.


https://github.com/user-attachments/assets/22320302-e344-486d-82a4-e3b55aaea245


The linker's job is to take the sorted list of procedures produced by the above algorithm and position the procedures accordingly.

### PH Basic Block Positioning
How does the Basic Block Positioning algorithm work (second prototype)? Throughout the control flow of a program, there commonly exist paths that are rarely actually executed, such as error checking or input checking. The intuition for the PH basic block positioning algorithm is that rarely executed blocks can be moved far away from the main execution path. This will increase the locality of the frequently executed blocks, and reduce the number of dormant instructions brought into the I-cache, compacting the cache lines to ideally only contain instructions that will be executed. This algorithm also relies on profiling information before repositioning any blocks. In order to position the blocks, the number of times each CFG edge is taken is recorded by the profiler. This information is helpful for determining which basic blocks are rarely accessed, and for determining the blocks that should be placed close together. 

After constructing the weighted CFG there are two algorithms that determine the positioning of the basic blocks. The first is a top-down algorithm, meaning the root nodes (entry basic blocks for a procedure) are placed first, followed by successor nodes. The second is a bottom-up algorithm, that creates chains of blocks that should be placed linearly next to each other in the new code.

Steps for Top-down Algorithm (Note this algorithm was not actually implemented in the original PH paper, has it been implemented elsewhere?):
For each procedure in program, do the following:
1. Place the entry block.
2. Place the highest weighted successor of the previous block.
3. Repeat step 2 until all successors of the current block have been placed already. 
4. From the remaining unplaced blocks, place the one with the highest weighted connection to any previously placed block.
5. Algorithm ends once all blocks have been placed.

Steps for Bottom-up Algorithm:
Note that a motivation behind this algorithm is to reduce the number of taken branches, thereby increasing the number of block fall-throughs, leading to better I-cache locality and matching the branch predictor preference to not take forward branches. (Modern work has investigated if this heuristic is still optimal based on the complexity of modern branch predictors such as TAGE, modern cache design, and modern prefetchers [6?].)
For each procedure in program, do the following:
1. Find the highest weighted edge in the weighted CFG. Join these two blocks together into a chain; note the direction of the edge matters, the parent node will be at the beginning of the chain, and the child node will be at the end of the chain.
2. Find the next highest weighted edge in the weighted CFG. If the child node of this edge is connected to the end node of an existing chain, extend the original chain to include the new node. If the parent node of this edge is connected to the beginning of an existing chain, extend the original chain to include the new node. Else, create a separate chain.
3. Repeat step 2 until all edges are processed. Some blocks may not be a part of any chain.


https://github.com/user-attachments/assets/f62e679c-5ad6-45f4-aa39-cba827d265f9

4. The next part of this algorithm involves ordering the chains in the final code layout. Place the entry node chain first. 
5. Referencing the motivation for this algorithm, chains should be placed in a way that minimizes the number of taken branches. For any node with two successors (a conditional branch), the chain including the block most frequently following the conditional branch should be placed before the chain with the block less commonly chosen by the condition. This is so the more commonly executed code is the fall-through after the conditional branch. The blocks composing each chain are placed next to each other in the same linear order they are in within the chain.
6. Repeat the chain placing process in step 5 until all blocks have been placed.

(Include animation for chain placements)

After all basic blocks have been reordered, the resulting layout places hot code toward the top of each procedure, while cold code condenses at the bottom. Pettis and Hansen extend this idea with a technique called procedure splitting, which physically separates the cold portion of a procedure and moves it outside the main function body into a separate region. The result of procedure splitting leaves the original procedure compact and consisting primarily of hot code, allowing it to fit within fewer memory pages, reducing the rate of instruction TLB misses.

The practical workflow of an application outlined in [codestitcher] for the PH algorithms is to first obtain profile data of a program's execution. Then, within each procedure, group the basic blocks as either being hot or cold based on the profile data. Afterwards, move the cold code out of the procedure. Then use the basic block chaining algorithm above to reorder the hot code. In practice the basic block chaining occurs after hot-cold splitting likely because this ordering reduces the time needed to run the chaining algorithm. After blocks are chained in each function, functions themselves are reordered. 

Overall, the Pettis and Hansen algorithms for basic block reordering, function placement, and procedure splitting laid the foundation for subsequent research in code layout, and is a heavy source of inspiration for the modern algorithms used in compilers such as LLVM.


## 1997 - _Cache line coloring

Following Pettis and Hansen's foundational algorithms, many subsequent works built upon them. One advancement is presented in _Efficient Procedure Mapping Using Cache Line Coloring_ by Hashemi, Kaeli, and Calder [2]. This work builds upon the PH procedure placement algorithm by making it cache conflict aware. A cache conflict occurs when two different instruction addresses map to the same cache set or line, causing one of the instruction’s cache block to evict the other from the instruction cache. Cache conflicts are particularly bad for direct-mapped instruction caches, which were common at this time.

Hashemi et al. identified that the PH algorithm did not account for the size or organization of the instruction cache. While PH placed frequently executed procedures close together in memory, their physical alignment could cause these procedures to compete for the same cache lines. This problem could occur when the coalesced procedure node chains become too large, or included large procedures that spanned many cache lines, which increases the likelihood that neighboring procedures would map to overlapping cache sets. Conflict misses can be detrimental to program performance, especially when performance is bottlenecked by the pipeline's frontend. Unlike the PH algorithm, Hashemi’s cache-coloring method takes into account each procedure’s size and cache-line mapping, allowing it to arrange procedures in memory to minimize conflicts.

This algorithm primarily focuses on the compatibility of two procedures with respect to the instruction cache, aiming to reduce first-generation cache conflict misses—that is, conflicts between directly related parent–child procedures in the call graph.

This algorithm primarily focuses on the compatibility of two procedures with respect to the instruction cache; the algorithm specifically wants to reduce "first-generation" cache conflict misses, meaning conflicts between directly related parent–child procedures in the call graph. An overview of this algorithm for a direct mapped cache adapted from _Efficient Procedure Mapping Using Cache Line Coloring_ [2] is as follows:

1. Each cache line is assigned a unique color. The total number of colors is the same as the number of lines in the instruction cache.
2. Similar to the PH procedure placement algorithm, profile data is collected to build a weighted call graph, where edge weights indicate call frequency.
3. The procedures in the call graph are split into "popular" and "unpopular" categories. Popular procedures have high call frequency, and are tightly connected in the call graph; unpopular procedures are the opposite.
4. Edges connecting popular procedures are sorted in descending order of weight. 
5. Popular procedures are placed in memory, in decreasing order of edge weight. For each procedure, the algorithm records its size (in cache line units), its assigned colours, and its unavailable set of colours. The unavailable set is the set of colors already used by any of its mapped parents or children in the call graph.
* If the current edge connects two unmapped procedures, they are merged into a single compound node, placed adjacent in memory, and assigned colors.
* If both procedures belong to different compound nodes, the nodes are concatenated into a larger one. During concatenation, the algorithm checks for color overlap. If their colors conflict, one node is shifted to a new location to eliminate overlap, leaving a gap in memory.
* If one procedure is unmapped and the other is already part of a compound node, the unmapped one is appended to that node under the same rules as above.
* When an edge connects two procedures within the same compound node, the algorithm checks if their colors conflict. If a conflict is detected, the procedure nearest to an end of the node is moved outward until it no longer uses any color in its unavailable set. If no conflict free placement exists, the procedure remains in place.
7. Unpopular procedures are used to fill the gaps created by after placing the popular edges in memory, interleaving hot code with some cold code within the procedure.

Overall, this work aims to modify the PH method by making the procedure placement algorithm cache-aware. The PH greedy chain merging method can become unstable if the merged chain exceeds the cache capacity, undermining the effectiveness of the original "closest is best" strategy. The algorithm can also be extended to caches with higher associativity. The paper also mentions that this algorithm works well with intraprocedural basic block ordering techniques and hot-cold procedure splitting, because if a procedure's hot code can either be condensed together within a procedure, or if the cold code can be outright moved out of a procedure, then the number of cache colours a procedure needs can be reduced, improving the focus of the colouring algorithm. This work also highlights the direction of code layout research at the time, where layout heuristics started to move in the direction of being more coupled to the underlying hardware. 


## 1997 - _Temporal-ordering placement_

Another algorithm inspired by the Pettis and Hansen method for procedure placement, and developed around the same time as the cache coloring approach, is Temporal-Ordering Placement by Nikolas Gloy and Michael D. Smith (1999) [3].
The main idea introduced in this work is that the placement algorithm should be aware of how procedures are interleaved during actual program execution, rather than considering only how frequently they call one another. Similar to the cache coloring method, it emphasizes that instruction cache conflicts should be considered by the placement algorithm. In the temporal ordering method, these conflicts are detected through temporal profile data, instead of by explicitly modeling the cache geometry, tracking when and how procedures execute relative to each other in time.

The main improvement of this work over the original Pettis and Hansen algorithm is that it factors in the temporal interactions of procedures, specifically how procedures actually interleave during program execution, into the placement heuristic, whereas the PH approach relies solely on caller/callee frequencies collected from a weighted call graph. The key insight is that procedures which execute frequently in close alternation are the most likely to interfere in the instruction cache and therefore should be placed to minimize temporal overlap.
To capture this behavior, the authors introduce the Temporal Relationship Graph (TRG), a profiling graph that records temporal interleaving between procedures. Each node in the TRG represents a procedure, and the edge weights between the nodes represent how many times two successive uses of procedure 1 were interleaved with at least one reference to procedure 2. The procedure placement algorithm itself follows a greedy merging process similar to PH, repeatedly joining the most heavily weighted edges into clusters based on the TRG structures. The authors also note that this algorithm can work on code sections of different granularity, such as at the basic block scale.

To actually execute this algorithm (assuming a direct-mapped cache here), first profiled program execution data is collected to build the required TRGs. The TRG is constructed from the profiled execution trace using a bounded buffer of recently referenced procedures in the trace. Each time a procedure P appears in the trace it is added to the front of the buffer. If P already exists in the buffer, then for every procedure Q appearing between the two references to P, the edge weight between P and Q is incremented. The previous occurrence of P is then removed from the buffer. 

In the procedure placement phase, two TRGs are used: one at the procedure level, and another at a finer granularity to help direct placement for procedures whose size is greater than the cache capacity. The procedure level TRG directs procedure placement decisions using a greedy, PH style merging process, but instead of simple adjacency weights, each merged node (or chain) is represented as a set of tuples describing the offsets of that procedure from the lowest cache address. Nodes are merged based on a cost function that considers the temporal conflict likelihood based on the procedures' offsets.

Mikolas Gloy and Michael Smith also describe an extension to this algorithm to move from an idea of a direct-mapped cache to a higher associativity cache, as well as an extension to multilevel cache hierarchies. This is not expanded on here for the sake of brevity.

Early enhancements to the PH procedure placement algorithms such as cache coloring and temporal ordering profiling were effective when instruction caches were smaller, with low associativity, and therefore were easily at risk of conflict. These two methods either explicitly modeled cache sets or tracked fine-grained temporal procedure interleavings, effectively reducing cache conflicts between neighboring procedures and improving instruction cache locality. However, as processor microarchitectures evolved, including larger and more associative instruction caches, more complex and speculative pipelines, sophisticated prefetchers, and high levels of instruction-level parallelism, these methods likely became less reliable, as they are not exploited today (at least within LLVM). Their cache models likely do not account for the complex and potentially opaque interactions within the CPU.  

For those reasons, LLVM has shifted, and is continuing to shift, towards using more flexible layout heuristics that can generalize the same code locality and overall performance improvement goals without using explicit cache modeling. Cache conflict awareness has become much less important in modern cost functions in LLVM, which now even use machine learning to to generalize code layout cost models to account for potential side effects of increasingly opaque microarchitecture. Neither the cache coloring approach nor the temporal ordering method appears to be directly implemented in any of LLVM’s current code-layout passes.
   
## 2017 - _HFSort and Call-Chain Clustering (C³)_

Jumping ahead to 2017, code layout research evolved to focus highly on data-center scale workloads, where massive codebases suffer from instruction cache and TLB pressure. With these workloads, function calls can often result in long jumps to far away locations that harm locality and instruction fetch performance.

One modern major advancement was introduced by the paper _Optimizing Function Placement for Large-Scale Data-Center Applications_ by Guilherme Ottoni and Bertrand Maher in 2017, from Facebook. This work introduced [HFSort](https://github.com/facebook/hhvm/tree/master/hphp/tools/hfsort), which is a lightweight, sample-based tool that handles profiling, reordering, and creates an ordered list of procedures for the linker to use as guidance. HFSort improves spatial locality with minimal profiling overhead. HFSort also incorporates an enhanced version of the PH procedure placement algorithm called Call-Chain Clustering (C³).

HFSort constructs a weighted call graph from sampled execution profiles. This call graph is then fed to the C³ (Call-Chain Clustering) layout algorithm, which determines the ordering of procedures in the final binary. 

C³ is similar to the PH algorithm in that it uses a greedy merging strategy based on edge weights that reflect execution frequency. However, there are important differences in the algorithm steps that make it perform better for large, data-center applications.

First, C³ uses a directed call graph, whereas PH uses an undirected one. This change is because calling direction is important; a procedure that calls another located before it in memory usually incurs a longer jump than calling one that follows it. The entire body of the caller must be skipped over to reach the callee’s entry point, increasing instruction fetch distance. By distinguishing callers from callees, C³ can alter layouts to minimize long backward jumps and improve instruction locality. Second, the final clusters of procedures (corresponding to PH's final coalesced procedure chains) are sorted based on a density metric (shown below), and the clusters are capped at a certain size to prevent suboptimal merging; the maximum cluster size is called the merge threshold, which is usually the size of a page.

[INSERT DENSITY EQUATION HERE]

The C³ algorithm works as follows:

1. Initialize clusters for each procedure in the directed call graph: each function begins in its own cluster.
2. Select the heaviest edge (highest weight) from the directed call graph.
3. Verify size constraints by ensuring both clusters linked by the chosen edge are smaller than the predefined merge threshold; if not, skip merging.
4. Merge clusters: append the callee’s cluster to its most frequently executed predecessor’s cluster. Note that the callee's cluster is placed after the caller's cluster, respecting the call order heuristic described above. 
5. Repeat steps 2–4 until all clusters have been processed.
6. Sort clusters by density to produce the final ordering of procedures.

After the creation of the procedure order, HFSort is able to produce a script for the linker that directs the linker in where to place the functions.

Another advancement described in this paper is the use of sample-based profiling for profile-guided optimizations. Previous profiling methods relied on compiler instrumentation, which required generating a special profiling build containing inserted counters for every call or branch. These instrumented builds were slower and sometimes distorted real execution behavior. The paper shows that by using the _perf_ sampling infrastructure available on Linux systems, profile information is much easier to collect. The perf infrastructure periodically interrupts execution to read hardware performance counters such as Last Branch Records (LBRs) and stack traces without modifying the binary. This approach dramatically reduced profiling overhead while producing representative data. The LBR hardware buffer, present in most modern Intel x86 CPUs, remains an important component for sample-based profiling today.

## 2018 - BOLT - Post link-time positioning optimizations

Following HFSort and the C³ algorithm, Facebook researchers produced another influential work in the field of code layout optimizations: a static post-link optimizer called BOLT. BOLT is built on top of LLVM and like HFSort, is a publicly available tool. BOLT was introduced in the paper _BOLT - Post link-time positioning optimizations_ by Panchenko et al. in 2018. It's goal was to improve the execution performance of massive data center workloads, like HFSort. BOLT extended the idea of using sample-based profiling methods to influence the linker's decisions, to now directly rewrite the binary after link time based on the profile data.

Profile data can be used at many places in the compilation chain. For example, profile data used at the IR level of compilation very effectively guides a a variety of early optimizations, such as function inlining. It has been seen frequently above that using profile data at link time is also very effective , largely for code layout optimizations. The authors of BOLT argue that although profile data inserted early in the compilation chain is extremely useful, sometimes the translation between the profile data and the IR representations of basic blocks and functions is difficult to follow, and innacurate. Applying profile data to the binary structure allows for a more accurate mapping of the runtime behaviour to the binary layout. 

Overall, BOLT is a modular framework relying on LLVM's existing disassembly tools that contains sixteen different optimization passes that are able to transform a compiled binary using profile data. The ninth pass does basic block reordering and hot-cold splitting, likely based closely off of the original PH heuristics to maximize fallthroughs, though the paper does not specify this precisely. The thirteenth pass does function reordering, applying HFSort. Another notable mention is pass five, which inlines some small functions. BOLT exposed that even for highly optimized binaries, there was still room for improvement by applying profile data to the binary after linking. Particularly, significant speedups were the result of post-link code layout transformations.



Dynamic layout changers?
## 2019 - _Codestitcher_

BOLT and much of the previous works' focus on function‑level reordering leaves openings for improvements, particularly regarding the interactions between basic blocks that cross function boundaries. Rahman et al. introduce [Codestitcher](https://github.com/rlavaee/codestitcher) in the paper _Codestitcher: Inter-procedural Basic Block Layout Optimization_ (2019). Codestitcher extends profile-guided layout to the level of individual basic blocks, and introduces a method for making cache-distance-aware placement decisions.

Codestitcher observes that while processors have evolved significantly, the L1 instruction cache architecture has barely changed. The paper states that from Pentium II (1997) to Coffee Lake (2017), L1 instruction cache capacity has only increased from 16 KB to 32 KB, with associativity growing from 4-way to 8-way. By contrast, code size in modern server workloads has expanded by orders of magnitude. 

Codestitcher generalizes Pettis–Hansen’s basic block reordering by allowing functions to be split into an arbitrary number of basic-block chains, which can then be freely interleaved across the whole program. This results in more flexible layouts than traditional hot–cold splitting, which is limited to two segments per function. The algorithm has two main phases, the first of which is basic block chaining. The algorithm represents the maximization of fall-through edges as a maximum weighted path cover problem over the control flow graph of the **entire program**. This is an NP-hard problem, and it uses an existing 1/2-approximation technique. The steps are as follows:

1. Remove self-loops from CFG.
2. Add zero weight edges to basic block pairs that do not already have edges.
3. Apply the [Hungarian algorithm](https://cp-algorithms.com/graph/hungarian-algorithm.html) algorithm to compute a maximum weighted cycle cover.
4. Break each cycle into a path by removing its lowest-weight edge. This is because blocks cannot be actually laid out in a cycle. To produce a real code layout, each cycle must be broken into a path so that the basic blocks can be arranged in a linear sequence.

This method is not always guaranteed to do better than the PH greedy approach, but it has a theoretical bound of being at least a factor of 1/2 from the optimal path coverage.

The second phase is the hierarchical merging of code segments. Codestitcher introduces distance-aware merging; two chains are considered d-close if transferring control between them involves jumping within d bytes. The algorithm iteratively merges chains to maximize the number of d-close control transfers. The merging algorithm works as follows:

For each distance level d:

2. Build a directed weighted call graph, where nodes are chains of basic blocks, and edges represent the number of d-close transfers between chains.
3. Build a max heap from the WCG, by inserting all positive-weight edges into the heap ordered by benefit density.
4. Select the heaviest edge weight in the graph and merge the chains it connects, updating the combined edge weights and max heap.
5. Update the WCG and heap until no positive-weight edges remain.

This hierarchical procedure begins with small distances (e.g., 4 KB or 32 KB) and progresses to larger ones, allowing the layout to align with the structure of the memory hierarchy (L1, L2, TLB).

Codestitcher argues that modern code layout needs to operate at a finer granularity than function level reordering alone, and that basic block placement that is cache distance aware and inter-procedural can cause significant improvements in frontend efficiency for large scale software. Codestitcher also argues that trying to force layout to favour branch prediction semantics (like backward jumps are taken) may conflict with locality goals. Essentially, code layout should be optimizing for locality should be the number one metric.

## 2020 - _Improved Basic Block Reordering_ 

As demonstrated by the many prior works, the dominant approach to basic block reordering has been based on the PH greedy fall-through maximization strategy, which views basic block layout as an approximation of the Traveling Salesman Problem (TSP) on a weighted execution graph. As pointed out by many of the prior works, modern architectures expose limitations in PH style heuristics, motivating more advanced and abstract models of code locality.

The _Improved Basic Block Reordering_ paper by Andy Newell and Sergey Pupyrev (2020) introduces Ext-TSP, a machine-learned cost model and a new chaining algorithm designed to produce better basic block orderings by incorporating hardware aware features that were not modeled by traditional PH style algorithms and heuristics. Prior methods assume that maximizing fall-throughs always correlates with optimal cache and front-end performance. However, the paper argues that hot paths can be split across cache lines even while being fall-through contiguous, and some non-fall-through jumps (conditional, backward, long-distance) meaningfully impact performance.

To overcome this, the authors propose Ext-TSP, which generalizes the original TSP score (to optimize fall-throughs) by including more relevant hardware features. Ext-TSP uses Bayesian optimization to automatically learn coefficients that maximize performance from the Ext-TSP cost function. Ext-TSP can be thought of as an ML-enhanced extension of the original PH heuristics. The new Ext-TSP cost function includes the following features:

* Fall-through edges (which are still the most valuable feature)
* Jump length (shorter jumps are better, because short jump targets may lie within the same cache line)
* Jump direction
* Branch type (conditional or unconditional)

Ext-TSP also builds upon the PH bottom-up greedy basic block chain merging strategy. Instead of merging chains based on the classic heuristic, chains are merged using the new ML-derived Ext-TSP score. Also, now when chains are merged, the algorithm can choose to split one of the chains in two smaller sub chains. Now there are six possible orderings for the algorithm to choose from when deciding how to merge the chains. This increases the search space over the original PH approach, which only allowed simple chain concatenation.

This improved PH algorithm was upstreamed into LLVM around Novermber 2021, mentioned in [this post](https://reviews.llvm.org/D113424). There was also an implementation of Ext-TSP in BOLT, and a message from user _ramanl_ (the first author of codestitcher) metions that this algorithm was implemented in Propeller as well (Propeller is described next).



* Intro to Ext-TSP 
* Traditional methods was a version of TSP (including PH), centered on maximizing fallthrough branches
* Specifically looks into PGO toolchain
* PGO can give approx 15% increase in performance, largely coming from code layout optimizations
* similar to prev paper, focuses on i cache and i TLB (virtual -> physical mappings for instructions)
* hardware is hard to predict, often proprietary. An algorithm focusing on only one component of system (i cache) problems could occur in another component (branch pred)
* State of the art algorithms was to maximize fallthroughs (From PH).
* Solving the weighted execution graph for BB ordering is mathematically similar to the TSP. Computationally hard.
* Existing heuristics attempted to maximize fallthroughs, without being optimal.
* Usually min cost flow solution (graph correcting) is done on noisy profile data. This paper does not do this, to make sure cold blocks remain cold, not mistakenly shifted to becoming a hot block. This method does not force the theoretical flow conservation.
* Features:
* jump length: shorter jumps are better. >64 bytes likely lands in same cache line.
* branch direction: predictors often say backwards taken, fwd not taken.
* Type of branch: conditional or unconditional? unconditional jumps are easier that conditional.
* Combine these features into a cost formula. ML learns coefficients for this cost function
* checked correlations/ predicatability comparing old tsp score and new one.
* Therefore use ML to figure out a solution that "parameterizes" the CPU components. Humans may not be very good at learning the best cost function.
* TSP not aware of cache and processor extra info 
* This paper is looking into a similar thing to the 1997 temporal ordering paper, that the location of the code in the cache matters. The previous paper focused on procedure placement, this one on basic block placement.
* TSP may put blocks in suboptimal cache line location ( a hot path could be spread over multiple cache lines)
* It may be better to optimize for cache line locality than for branch fallthroughs
* Introduces Ext-TSP: A new score function based on machine learning to better model a cache system.
* Used Bayesian optimization to search for the best features + weights to use in this score function.
* What features were looked at?
* Jump length
* Jump direction
* Conditional or unconditional jump?
* What was found?
* Fallthroughs were still a great feature to optimize
* But non fallthrough jump directions still matter, and there are important differences in performance relating to their distances.
* introduce new algorithm: Similar to the PH bottom up chaining algorithm, this new one creates chains of basic blocks. However, chains are merged differently. Chains are now merged with each other based on the ext-TSP heuristics, greedily. Include gif for this.
* Introduce chain splitting during merging, to combat greedy short sightedness. Chain splitting now no longer merges the start of one chain to the end of another (like PH), instead the chains get split up and the BBs within the two merging chains can get rearranged to create the most optimal permutation (in regards to ML learned heuristic score)
* (look into the other heuristics mentioned in the eval section)
* performance benefits come largely from I chache miss reductions (expected)
* For small benchmarks the gains are not so good. This optimization is good for big programs that have an instruction fetch bottleneck. If a program does not have front end instruction fetch bottlenecks, may not be so good (not good on SPEC)
* Is this still the state of the art? This algorithm was merged into LLVM around 2019, as the paper recommended while more semantics are available (applied earlier in the compiler process, compared to post link in BOLT) What about codestitcher? they came out at around the same time.


## 2021 - _Extended TSP Improvements?_



https://reviews.llvm.org/D152833

## 2023 - Propeller: Link-time positioning optimizations 
* warehouse scale applications would heavily benefit from parallelized builds. BOLT's disassembly is not parallelizable.
* Post link optimizations only recently cared about after realizing that "the injection of profiles" can yield significant performance improvements
* BOLT's assembly reordering is fragile? inexact for CISC? what about RISC where instructions are the same length
* BOLT takes a lot of time, takes a lot of memory. It faces scaling challenges, and the disassembly may be messy and risky, which is incompatible with large warehouse applications.
* instead of disassembling and rewriting, propeller does profile guiding relinking, built for distribution - a "Relinking optimizer" for warehouse scale workloads
* (a lot of inlining happens at link time, when other libraries are identified)
* Relinking happens in 4 stages,
* 1. compile code with standard optimizations
* 2. when binary code in generated, also generates a BB address map: lookup table stored in elf section of the file, links hardware profile information (mem addresses) to the basic blocks. Binary size is larger, but does not affect runtime performance
* Collect profile information, such as LBRs again, function calls, and use address map to link the hardware profile data to the blocks, and how often they are executed. (But how does it actually collect this data?)
* Uses the ext-tsp algorithm to optimize ordering of basic blocks. (Is this used for procedure placement as well?'
* 4. Hot cold splitting. A lot of code is cold code. Then propeller only modifies hot object files, getting rebuilt in parallel.
* Then re link the hot and cold code, propeller modifies compiler to break down functions into basic block sections, so linker is able to reorder blocks with fine granularity, without directly modifying assembly code.
* Any new optimizations? Function splitting. Can move cold functions out of the way... I TLB will have less misses (40% less?) . Old LLVM splitting techniques require extra function calls to jump to the cold code. Propeller avoids adding these function calls somehow... 
* Can move blocks INTERPROCEDURALLY. 
* Propeller tries to combine as many basic blocks into a section as possible
* Performance similar to BOLT, but propeller is stable and reliable, used on many google cores.
* Basic block sections for hot cold splitting is very good. Can a similar idea be done earlier in the compilation chain?



## 2023 - CDSort / CDSplit



### Differences in Target Architecture 

### Modern/future research directions

(THE ABOVE ARE IN CHRONOLOGICAL ORDER, BELOW IS ANYTHING SPECIFICALLY LLVM RELATED WHICH WILL BE LINKED TO THE INDIVIDUAL PASS PAGES)

### Code positioning in LLVM

* CodeLayout.cpp [LINK TO FILE PAGE IN WIKI]
** "The file implements "cache-aware" layout algorithms of basic blocks and functions in a binary."
** This pass is not run alone, it is called by other layout passes such as MachineBlockPlacement.cpp, PGO function reordering [PGOFunctionOrder, FIND THIS PASS], and post-link optimizers [LINK THESE ALSO].
** It is run during the Codegen part of the pipeline
** Explain how the Edges are merged, and how chaining is done, and explain the Ext-TSP algorithm.
** This pass is intended to be used with profile info, but it also can be run without it (explain how).

* MachineBlockPlacement.cpp [LINK TO PASS PAGE IN WIKI]

* MachineFunctionSplitter [LINK TO PASS PAGE IN WIKI]
** follows PH algorithms of clumping hot code sections close together and moving cold sections far away

* PGOFunctionOrder [LINK TO PASS PAGE IN WIKI]



## Code positioning in LLVM

### 2021 - MachineBlockPlacement.cpp is updated to improve basic block ordering by using Ext-TSP algorithm

### Without PGO in LLVM 

### Link-time positioning optimizations related to LLVM (Maybe?)

### Post link-time positioning optimizations related to LLVM (BOLT)



### Random Questions
* Are there different/further intuitions for altering code layout based on current state of the art architectures?
* How has PH's procedure placement algorithm been adapted to use weights for code layout passes that do not have access to profiling data - search source code for this
* Why is the PH procedure graph undirected?
* Are there more in depth algorithms for determining which basic blocks should be closest together, beyond counting edge executions?
* Any updates for the algorithm 2 for PH BB placement based on modern branch predictors? Or is it still a good heuristic to reduce taken branches for the sake of the I-cache (Update: still seems to be true)
* Any work done for finding ML based heuristics for procedure placement similar to ext-TSP for BB placement?
* Why is the bottom up approach to the BB PH TSP preferred over the top down one? The PH paper mentioned evaluating the bottom up one instead of the top down one because it performed slightly better. Is this still true considering recent upgrades to the algorithm? 
* More recent papers that improve on the PH algorithms focus a lot on the location of code in the I-cache and across the pages. 
* Can Ext-TSP work on inter-procedure block placement?
* Does LLVM combine procedure inlining and procedure placement in any way, are there passes that cares about both at once? Does such a pass exist? Should they be done together? In the spirit of having a holistic view of code layout optimizations it would seem strange not to include inlining in PGO procedure placement passes / at link time.
* Are there further architectural components beyond the last branch records that could help collect better profile data for code layout?
* PGO VS LTO



### Temporary Bibliography
[1] https://dl.acm.org/doi/pdf/10.1145/93548.93550 PH
[] https://cseweb.ucsd.edu/~calder/papers/PLDI97-Color.pdf Cache Line colouring
[2] https://www.engineering.iastate.edu/~zzhang/courses/cpre585-f04/reading/smith-csur82-cache.pdf
[3?] https://dl.acm.org/doi/pdf/10.1145/330249.330254 Temporal ordering (long one)
[4?] https://research.facebook.com/file/239900718045884/cgo2017-hfsort-final1.pdf C3
[5?] https://dl.acm.org/doi/pdf/10.1145/3302516.3307358 Codestitcher
[6?] https://arxiv.org/pdf/1809.04676 Improved Basic Block Reordering
[?] https://arxiv.org/pdf/1807.06735 BOLT
[?] https://arxiv.org/pdf/2211.09285 Optimizing Function Layout for Mobile Applications (Remove this probably)

