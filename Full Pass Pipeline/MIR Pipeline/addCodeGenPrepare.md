# addCodeGenPrepare

**Pass to prepare LLVM IR for code generation. [[1]](#1) [[2]](#2).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addCodeGenPrepare.png?raw=true" />

### Details

| Subpipeline: if (getOptLevel() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| addPass([createTypePromotionLegacyPass](https://llvm.org/doxygen/namespacellvm.html#a1d1fac35a424195b35f9986e09c767e0)()); |

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && \![DisableCGP](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#aa230af5948fe3d62a51ecd26e741428f)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createCodeGenPrepareLegacyPass](https://llvm.org/doxygen/namespacellvm.html#a865ae563bea8062ebf0dcc035ccc2e82)()); |

**End of addCodeGenPrepare Helper Function**



## References

[1] [https://llvm.org/doxygen/RISCVTargetMachine_8cpp_source.html#0496](#1)

[2] [https://llvm.org/doxygen/TargetPassConfig_8cpp_source.html#l00958](#2)

