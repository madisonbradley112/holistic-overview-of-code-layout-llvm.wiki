# addISelPasses

**Adds target-specific instruction selection passes needed to go from IR to MIR representation. Includes target specific optimizations  [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addISelPasses.png?raw=true" />


### Details

| Subpipeline: if ([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->useEmulatedTLS()) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createLowerEmuTLSPass](https://llvm.org/doxygen/namespacellvm.html#aa056033b705b6b01dd0b66a7c2768f56)()); |

- PM->add([createTargetTransformInfoWrapperPass](https://llvm.org/doxygen/namespacellvm.html#aa8ad0e32701379660f985ce4d8062c91)([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->getTargetIRAnalysis()));
-  [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createPreISelIntrinsicLoweringPass](https://llvm.org/doxygen/namespacellvm.html#a68583937d5fcdb0dc6abeba91d6add60)());
-  [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createExpandLargeDivRemPass](https://llvm.org/doxygen/namespacellvm.html#a9e1e62a3b5e6f9b035c9b0c51cb57611)());
-  [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createExpandFpPass](https://llvm.org/doxygen/namespacellvm.html#ad8c6cf9c14d47fdc8cd178458dd1c1a5)([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)()));
-  [addIRPasses](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a835d2863dbd2cfd8c184a6a94923b61f)();

- [addCodeGenPrepare](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a3082a93fec84f7658664ce7b4840b15c)();
- [addPassesToHandleExceptions](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab62c47f0d5cf32fb2cf858e9f2cdc646)();

- [addISelPrepare](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#acd370e6335630ad711de582b8bb2fd72)();
- return [addCoreISelPasses](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#abd0a30a0d745cbd0dbdbc8bdf18afe7e)(); 

**End of addISelPasses Subpipeline**



## References

[1] [https://llvm.org/doxygen/TargetPassConfig_8cpp_source.html#l01080](#1)

