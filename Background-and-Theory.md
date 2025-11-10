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


Note that the algorithm cannot always satisfy all preferences. For example, in step X of the Gif ...

Overall, the PH algorithms for both basic block reordering and function placement paves the way for all the work that follows, leading up to the modern day code layout algorithms used in LLVM.


###1997 - _Cache line coloring

Following Pettis and Hansen's foundational algorithms, many future works have been introduced that improve them. One of these improvements is from the paper _Efficient Procedure Mapping Using Cache Line Coloring_ [2] by Hashemi et al. This work builds upon the PH procedure placement algorithm by making it cache conflict aware. A cache conflict occurs when two instructions at addresses in physical memory map to the same cache line in the instruction cache. This is particularly bad for direct-mapped instruction caches, which was common at this time in CPU architecture. A problem that Hashemi et al. identified with the PH procedure layout algorithm is that it was not aware of the size and type of instruction cache. The PH algorithm may place hot procedures close together in memory; however, based on their physical addresses they could conflict with each other in the cache. This can happen when the procedure placement chain becomes too large, or if there are very large procedures within a chain that spread the procedure's code across many cache lines, thereby increasing the likelihood of its most frequently called neighbors' cache addresses looping around and conflicting with the big procedure. These conflict misses can be detrimental to program performance, especially when performance is bottlenecked by the early pipeline stages of instruction fetching. The PH method also does not consider the size of each procedure like this method does.

This algorithm primarily focuses on the compatibility of two procedures regarding the I-cache; it specifically wants to reduce "first-generation" cache conflict misses, meaning immediate parent-child relationships in the graph should not conflict. An overview of this algorithm adapted from _Efficient Procedure Mapping Using Cache Line Coloring_ [2] for a direct mapped cache is the following:

1. Each cache line is assigned a unique colour. The amount of colours used is proportional to the size of the I-cache.
2. Similar to the PH procedure placement algorithm, profile data is collected for a program in order to build a weighted call graph.
3. The procedures in the call graph are split into "popular" and "unpopular" procedures. Popular procedures have high call frequency, and are tightly connected in the call graph. Unpopular procedures are the opposite.
4. Popular edges are sorting in descending order of weight. 
5. Popular procedures are now mapped to memory locations, in decreasing order of edge weight. For each procedure, the algorithm records its size (in units of cache lines required to hold the procedure), its cache colours, and its unavailable set of colours. The unavailable set is the set of all colours that are used by any already mapped immediate parents and children in the call graph. 
6. During procedure mapping, if the next edge connects two procedures that both have not been mapped yet, these nodes can be merged into a single node and placed next to each-other in memory, and are assigned cache colours. If the next edge connects two procedures that are both part of separate compound nodes, they are concatenated into a larger compound node. During the concatenation process, the algorithm makes sure that the two procedures do not conflict. If the colours used by both nodes overlap, they must be shifted apart, leaving a gap in the memory layout. If the next edge connects an unmapped procedure with a procedure in a compound node, they are similarly concatenated. The unavailable set becomes important once the algorithm needs to map edges that connect two procedures that are a part of the same compound node. The algorithm checks if the two procedures' assigned colours overlap; if so, the algorithm moves one of the procedures away, constrained to not be placed in any colour included in its unavailable set. This creates a gap between the conflicting procedures. Sometimes the colour constraints for a procedure cannot be satisfied, based on the size of the procedure, and which and how large its direct neighbors are. 
7. Unpopular procedures are used to fill the gaps created by after placing the popular edges in memory, interleaving hot cold and cold code within a procedure.

Overall, this work aims to modify the PH method by making the procedure placement algorithm cache-aware. The PH greedy chain-merging method can become unstable if the merged chain exceeds the cache capacity, undermining the effectiveness of the original "closest is best" strategy. The algorithm can also be extended to caches with higher associativity. The paper also mentions that this algorithm works well with intraprocedural basic block ordering techniques and hot-cold procedure splitting, because if a procedure's hot code can either be condensed together within a procedure, or if the cold code can be outright moved out of a procedure, then the number of cache colours a procedure needs can be reduced, improving the focus of the colouring algorithm. This work also highlights the direction of code layout research at the time, where layout heuristics started to move in the direction of being more coupled to the underlying hardware. 


## 1997 - _Temporal-ordering placement_

Notes:
* Focuses on procedure placement
* Changes how profiling is done compared to PH. PH only counts caller/callee relations, this paper adds a time dimension (cares about how procedures are temporally related)
* Highlights that the goals of code placement algorithms are to minimize I cache conflicts (I caches are usually direct mapped at this time?) 2. To keep instructions executed around the same time in the same working set, which minimizes page thrashing caused by code spread across many different pages being executed sequentially in close temporal space; this also relates to TLB misses. too much virtual memory paging.
* L1 direct mapped for speed
* mem block can only be stored in one specific cache line,  have modulo address conflict problem with other blocks. Can thrash.
* this paper aims to place blocks that are executed in frequent alternations in memory locations that would not cause modulo conflicting address problem.
* Says PH's weighted call graph does not contain enough information for block placement. (Says nothing about procedure interleaving)
* PH WCG's resulting placement may be very suboptimal because it does not recognize procedure execution patterns.
* Introduced temporal algorithm...
* Keeps PH greedy graph merge, changes the weight meanings. Determined cache relative alignment to minimize conflicts.
* These cost estimates are much better predictors compared to PH?
* Good performance improvements
* L1 opt placement could be worse due to tradeoff with L2, paper explains a compromise
* Increases search space to account for L2 cache (finds best L1 spots, and searches nearby L1 spots if any of the are also the best L2 spots)
* The effects of this new algorithm on TLB misses and paging systems:
* Problem is solving the modulo conflicts reduces spacial locality between temporally related code segments. Generally not good for TLB.
* Combines a spacial locality method (heuristic) into the above algorithm
* Focus only on some procedures, because only a portion of total procedure relationships have cache conflict issues. 
* JIT dynamic relocation mentioned

Something interesting to note is that most modern procedure placement algorithms do not focus directly on reducing cache conflicts. This is likely because modern instruction caches have higher associativity, which reduces the risk of conflict misses for frequently executed neighbor functions. Modern instruction prefetchers may also make static cache analysis more difficult.  Likely due to this increased associativity, modern heuristics value procedure locality over reducing cache conflicts to the point where cache conflicts no longer even factor into the cost functions used. Neither this method nor the cache coloring method appear to be directly integrated in any of LLVM's code layout passes today.
   
## 2017 - _Call-Chain Clustering (C³)_
* About massive programs, already heavily optimized code
* In such massive code the sequential instructions can often be far apart spatially 
* Same I cache and TLB hit rate targets as previous
* Looking at function placement
* sample based profiling(?) perf?
* PH procedure placement has logical problem, this paper approaches the problem that the PH WCG is undirected
* introduces call chain clustering algorithm to fix this
* C3 uses directed call graph
* Problem of jumping forward or backward, as well as length of jumps
* page size important: specifically 4KB page size (could this be altered), optimize within pages
* Talk about huge pages

## 2018 - BOLT - Post link-time positioning optimizations
* Static post link binary optimizer built on LLVM
* Previously, the thought was that using profile data early is ideal.
* Huge warehouse scale applications are frontend-bound. Performance bottlenecks occurred at instruction cache level.
* PGO methods used sampling and built-in hardware counters to get profile data, without needing to instrument code. BOLT builds on this. Some other methods inject profile data early at the IR stage, which can help early optimizations. However, mapping hardware counter data to early IR can be inaccurate. BOLT's mapping is much more accurate for low level optimizations.
* Original ideas thought early profile usage is very important for optimizations like function inlining. However, the accuracy benefits for code layout are significant. Hard to map from highly optimized code back to IR.
* Increased speedup over already highly optimized code
* BOLT uses sample based profiling instead of instrumented profiling - reduces profiling cost
* When to insert profile data? Can insert it early at IR level, or at the very end. BOLT argues that using profile data early in compilation is difficult because it is hard to map the profile data to the IR after various optimizations. The binary on the other hand is exactly what the profiler collected data on, operates after changes like inlining and loop unrolling etc.
* Once again, looking to reduce I-cache occupancy. Uses low level information to make architecture 
* For basic block reordering, Once again uses the heuristic of maximizing fallthroughs.
* Needs linker relocation info
*HFSort state of the art here?



* For procedure placement uses a weighted call graph from the profile data with the goal of placing functions that call each other often close together. Reduces instruction TLB misses.
* Uses HFSort
* Overall, wants to put the hot code close together.
* Relies on last branch records from the hardware itself for a significant portion of the speedup.
* rely on disassembly, so optimizer can rewrite the assembly






Dynamic layout changers?
## 2019 - _Codestitcher_
* Prefetcher can be pretty bad by filling cache with useless next line fetches
* PH too course grained of a heuristic, can't optimize within procedures, need to break A down into many paths so exits of A can be next to entries of B (caller with different callees)
* operates on BB level interprocedurally, can split procedures into parts and interwoven with callee functions
* At the time, best function reordering in LLVM PGO was C3.
* Really good for large pages (layout and page size are highly linked)
* Modern processors keep changing their static branch predictor behaviour. Therefore modern code layout should focus on code locality over branch predictor behaviour
* Massive link time (approx 5x longet to build)
* however their prototype might be really slow, what if it is integrated into LLVM's linker (lld)

 



## 2020 - _Improved Basic Block Reordering_ 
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

