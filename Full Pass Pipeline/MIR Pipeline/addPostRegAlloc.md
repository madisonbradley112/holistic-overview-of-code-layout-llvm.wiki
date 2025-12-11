# addPostRegAlloc

**Allows targets to add passes that should be run after register allocation [[1]](#1)[[2]](#2).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addPostRegAlloc.png?raw=true" />


### Details

| Subpipeline: if (TM->getOptLevel() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && [EnableRedundantCopyElimination](https://llvm.org/doxygen/AArch64TargetMachine_8cpp.html#ab116eea21c829ed214f066676ba08711)) |
| ------------------------------------------------------------ |
| addPass([createRISCVRedundantCopyEliminationPass](https://llvm.org/doxygen/namespacellvm.html#a76150f5c071558a6335ef1a6d698fc15)()); |

**End of addPostRegAlloc Helper Function**



## References

[1] [https://llvm.org/doxygen/RISCVTargetMachine_8cpp_source.html#0628](#1)

