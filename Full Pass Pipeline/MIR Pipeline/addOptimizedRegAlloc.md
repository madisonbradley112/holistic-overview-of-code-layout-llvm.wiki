# addOptimizedRegAlloc

**Adds target-independent passes associated with register allocation (including those passes tightly coupled with register allocation) [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addOptimizedRegAlloc.png?raw=true" />

### Details

- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[DetectDeadLanesID](https://llvm.org/doxygen/namespacellvm.html#a8b041ac21b02783220e6d32e943e1c8d));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[InitUndefID](https://llvm.org/doxygen/namespacellvm.html#a19f0d598a96bac224de3572f125e1e1b));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[ProcessImplicitDefsID](https://llvm.org/doxygen/namespacellvm.html#aa38acb33ffcc1e45797c032c78e27b4b));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[UnreachableMachineBlockElimID](https://llvm.org/doxygen/namespacellvm.html#a70cb5551cd5db9b668e9a50ebd27241a));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[LiveVariablesID](https://llvm.org/doxygen/namespacellvm.html#ab80163ae002e9cec63a9e279d5b1c2d7));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[MachineLoopInfoID](https://llvm.org/doxygen/namespacellvm.html#a60b90e9a630631cf67aaef4679ffbf62));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[PHIEliminationID](https://llvm.org/doxygen/namespacellvm.html#ae50f7215c4832bcfb5ffb377f964e061));

| Subpipeline: if ([EarlyLiveIntervals](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a8ffb2e528b44f0c9a785d0458264ba03)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[LiveIntervalsID](https://llvm.org/doxygen/namespacellvm.html#af56d7262a98bdac56243b683eedcbde5)); |

- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[TwoAddressInstructionPassID](https://llvm.org/doxygen/namespacellvm.html#adcdd39e0229ebb0b23f143d644d2d1f7));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[RegisterCoalescerID](https://llvm.org/doxygen/namespacellvm.html#a1a97dc750eaae6c6c05a7f2ab03cdffc));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[RenameIndependentSubregsID](https://llvm.org/doxygen/namespacellvm.html#aec21ef731065e5fd86dcb1a64d077918));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[MachineSchedulerID](https://llvm.org/doxygen/namespacellvm.html#a4f3ce4ffd1eecf7a4fef2cce86560b1a));
- [addRegAssignAndRewriteOptimized](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a94d238c15b46f46b3e99ec226fa26402)()

| Subpipeline: if ([addRegAssignAndRewriteOptimized](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a94d238c15b46f46b3e99ec226fa26402)()) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[StackSlotColoringID](https://llvm.org/doxygen/namespacellvm.html#a947df27369e5b0e5d44b3109f1cc592d)); |
| [addPostRewrite](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#affca44185a11657af16a1e67a63b78bd)(); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[MachineCopyPropagationID](https://llvm.org/doxygen/namespacellvm.html#af5dc78ed1fd5966782d85bf389333790)); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[MachineLICMID](https://llvm.org/doxygen/namespacellvm.html#aec913d7a94874651981c1017ac8ef6e0)); |

**End of addOptimizedRegAlloc Helper Function**



## References

[1] [https://llvm.org/doxygen/TargetPassConfig_8cpp_source.html#l01468](#1)

