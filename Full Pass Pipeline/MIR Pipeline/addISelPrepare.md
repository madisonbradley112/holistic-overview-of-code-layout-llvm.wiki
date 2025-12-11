# addISelPrepare

**Adds target-specific transformations that prepare for instruction selection.  [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addISelPrepare.png?raw=true" />

### Details

- [addPreISel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c4939ec0b463c69e5776eb3f336a964)();

| Subpipeline: if ([requiresCodeGenSCCOrder](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0a8fe59aa27ee157f47094d5dd3b88ec)()) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(new [DummyCGSCCPass](https://llvm.org/doxygen/classllvm_1_1DummyCGSCCPass.html)); |

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createObjCARCContractPass](https://llvm.org/doxygen/namespacellvm.html#ae6a777d1d62e947be79a5614bb1b309f)()); |

- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createCallBrPass](https://llvm.org/doxygen/namespacellvm.html#a350e06aa2a9415a7ac9e6f04ed986bb9)());
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createSafeStackPass](https://llvm.org/doxygen/namespacellvm.html#a22a1f99d7420b03a81202ab5f472294b)());
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createStackProtectorPass](https://llvm.org/doxygen/namespacellvm.html#a49b66d2bc8bfeae7d8f8ad08152b0402)());

| Subpipeline: if ([PrintISelInput](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a2299fa2c21b5a1fc242277cbc08a739b)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createPrintFunctionPass](https://llvm.org/doxygen/namespacellvm.html#ae986bbb8ede3bbd935685f733a681e59)([dbgs](https://llvm.org/doxygen/namespacellvm.html#a7c46c742c31be54870e2038048e6b391)(), "\n\n*** Final LLVM Code input to ISel ***\n")); |

| Subpipeline: if (\![DisableVerify](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a72636f8e2bd44dd56cadc71aac4f5156)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createVerifierPass](https://llvm.org/doxygen/namespacellvm.html#aac2073c3be63cdfc90ca3485173633f6)()); |

**End of addISelPrepare Subpipeline**



## References

[1] [https://llvm.org/doxygen/TargetPassConfig_8cpp_source.html#l00965](#1)

