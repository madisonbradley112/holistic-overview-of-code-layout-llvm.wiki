Passes that code reordering/restructuring passes find useful/rely on:
BranchProbabilityInfo.cpp
 - 

Passes that reorder and restructure code:

MachineBlockPlacement.cpp


Layout passes tend to fix some of the bloat caused by aggressive function inlining

1. Hot-cold splitting (IR pass)
- Hot cold split pass uses profile data or static heuristics (when no profile info is available)
- cold blocks can be identified structurally as blocks that are post dominators in a CFG, (where execution paths always go). This is frequently where infrequent error handlings are sent to, so these blocks are likely cold. Cold region is expanded by finding other blocks that this cold block dominates. Now take these blocks into a cold function, marked as "no-inline" so no inliners undo the work. The linker places this function into a separate section, a "cold" section. The original function gets the cold blocks replaced by an unconditional call to the cold function. This is an important transformation to happen early, because it simplifies the CFG.

Machine function splitting (Code gen pass)
- Hot cold splitting is done again, but this time at the finer-grained codegen level. This is because there are finer, machine specific, details at this level. Register usage is known, instruction size is also known. Cold machine blocks moved into a .text ".unlikely" section on linux. The linker ensures that all cold functions are located very far away (density based layout).

Basic block sections (Post code-gen pass? related to propeller -basic-block-sections flag)
- Code can be split at an even finer granularity. Basic blocks can be given their own sections, as an isolated and addressable unit. Blocks can be given tags so that functions can turn into heavily reorganizable blocks of code. Linker can use PGO data and has more freedom to move blocks inter-procedurally around so close blocks are executed close in time. Often, fallthroughs have to be converted to jumps.


##Intra-Procedural placement

- Maximize fallthroughs within functions for the remaining hot code.

Block Placement (IR level)
Does such a pass exist? Not currently. There used to be early passes at the IR level that would change the orderings of basic blocks. These older passes have been defunct on LLVM for many years. These older passes include:

CodePlacementOpt.cpp - Seems to be an older code placement pass that was made redundant by the introduction of MachineBlockPlacement.cpp.

BasicBlockPlacement.cpp

The following image is from a commit message to remove the old BasicBlockPlacement.cpp pass for these reasons:
"This pass was based on the previous (essentially unused) profiling
infrastructure and the assumption that by ordering the basic blocks at
the IR level in a particular way, the correct layout would happen in the
end. This sometimes worked, and mostly didn't. It also was a really
naive implementation of the classical paper that dates from when branch
predictors were primarily directional and when loop structure wasn't
commonly available. It also didn't factor into the equation
non-fallthrough branches and other machine level details." - Chandler Carruth, LLVM Dev

<img width="577" height="571" alt="image" src="https://github.com/user-attachments/assets/66d048fb-84a5-40a0-a789-939fc85daa9d" />

[This conversation](https://groups.google.com/g/llvm-dev/c/lza4C_gHWWI/m/e0peNOeJ6SYJ) between LLVM developers documents the transition from the IR level BasicBlockPlacement.cpp pass to the current MachineBlockPlacement.cpp pass. 

"The biggest problem with doing block layout at the IR level is that you don't have the final CFG. Lots of passes can modify the CFG, and they will have to rely on the sorts of local heuristics that already exist (and are known to perform poorly in some cases) to redo block layout after these changes. You also can't represent jump fall-throughs in the mid-level IR (nor should you be able to)." - Cameron Zwarich

Here is the [LLVM commit](https://git.applefritter.com/6502/llvm-6502/commit/db35087d21f09fdde81cab7e12fc0bcd8b7d00e9?files=lib%2FCodeGen%2FCMakeLists.txt) that describes the initial version of the MachineBlockPlacement.cpp pass. 

Some interesting developments to MachineBlockPlacement.cpp since its introduction:

- [This LLVM developer discussion](https://reviews.llvm.org/D113424) documents a variety of changes made to the LLVM source code to integrate tail duplication with machine block placement so they can happen at the same time. The MachineBlockPlacement.cpp pass now is able to duplicate small blocks during layout reordering to create longer fallthrough chains.



These older passes seem to be reliant on a BranchProbabilityInfo.cpp analysis pass that still exists in modern LLVM.

- uses profile data to make sure blocks with the highest execution frequency are first, and near each other in the final funciton. Fallthrough paths should be the hottest blocks.
- Without PGO data, uses a depth-first traversal of the CFG as a heuristic, because ordering blocks based on LLVM's depth-first traversal is a fairly good way of structuring the code for locality.

Machine Block placement (Code-gen level)
- Forms chains of basic blocks, uses branch probability data from PGO. Prioritiezes path ordering based on structual importance, optimizes inner-most loops outward. If-else blocks get rearranged here as well. 


Sources:
https://www.youtube.com/watch?v=Q8rqGg6vHAE Hot cold splitting LLVM video
https://groups.google.com/g/llvm-dev/c/lza4C_gHWWI/m/e0peNOeJ6SYJ
https://llvm.org/doxygen/MachineBlockPlacement_8cpp_source.html MachineBlockPlacement.cpp


