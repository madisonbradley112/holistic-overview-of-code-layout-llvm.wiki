# addPreRegAlloc

**Adds passes to be run immediately before register allocation [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addPreRegAlloc.png?raw=true" />

### Details

- addPass([createRISCVPreRAExpandPseudoPass](https://llvm.org/doxygen/namespacellvm.html#adaa029f7ed7de899e47b6ae7a6120f56)());

| Subpipeline: if (TM->getOptLevel() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| addPass([createRISCVMergeBaseOffsetOptPass](https://llvm.org/doxygen/namespacellvm.html#a5a549303bf280815782bf81577d58776)()); |
| addPass([createRISCVVLOptimizerPass](https://llvm.org/doxygen/namespacellvm.html#a3952590814ba27de1aad2ac4c5ff442e)()); |
| addPass([createRISCVPreAllocZilsdOptPass](https://llvm.org/doxygen/namespacellvm.html#a72985a4e7ae6e62972e3fe0f4fe41ee9)()); |

- addPass([createRISCVInsertReadWriteCSRPass](https://llvm.org/doxygen/namespacellvm.html#a31613c591f6cc634214309bb9792843c)());
- addPass([createRISCVInsertWriteVXRMPass](https://llvm.org/doxygen/namespacellvm.html#ae2b1f300c5180be6e27b6f08da1a3d3a)());
- addPass([createRISCVLandingPadSetupPass](https://llvm.org/doxygen/namespacellvm.html#a022532c07c2d87c2e2b2c1600d639371)());

| Subpipeline: if (TM->getOptLevel() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| addPass(&[MachinePipelinerID](https://llvm.org/doxygen/namespacellvm.html#aa9a507e59c5cebcb4277894157ceebb3)); |

- addPass([createRISCVVMV0EliminationPass](https://llvm.org/doxygen/namespacellvm.html#a89fd1402f595da934643622769c89488)());



**End of addPreRegAlloc Helper Function**



## References

[1] [https://llvm.org/doxygen/RISCVTargetMachine_8cpp_source.html#0603](#1)

