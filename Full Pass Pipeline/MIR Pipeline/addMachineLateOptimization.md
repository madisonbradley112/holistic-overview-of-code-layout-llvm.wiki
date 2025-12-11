# addMachineLateOptimization

**Helper function to add passes post register allocation that optimize machine instructions. [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addMachineLateOptimization.png?raw=true" />


### Details

- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[MachineLateInstrsCleanupID](https://llvm.org/doxygen/namespacellvm.html#a6d504656f6cc4feb09837a202a4bac92));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[BranchFolderPassID](https://llvm.org/doxygen/namespacellvm.html#ae39ec6579da91ce8fa292f0a7205d98d));

| Subpipeline: if (\![TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->requiresStructuredCFG()) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[TailDuplicateLegacyID](https://llvm.org/doxygen/namespacellvm.html#a35f37733d6182da960aeaa10f5df2e16)); |

- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[MachineCopyPropagationID](https://llvm.org/doxygen/namespacellvm.html#af5dc78ed1fd5966782d85bf389333790));

**End of addMachineLateOptimization Helper Function**



## References

[1] [https://llvm.org/doxygen/TargetPassConfig_8cpp_source.html#l01531](#1)

