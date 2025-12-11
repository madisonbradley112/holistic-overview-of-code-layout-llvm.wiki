# buildDefaultAAPipeline

**Sub-pipeline to add alias analyses [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/IRPassImages/buildDefaultAAPipeline.png?raw=true" />

### Details

| Subpipeline: if (TM)                                         |
| ------------------------------------------------------------ |
| TM->registerEarlyDefaultAliasAnalyses([AA](https://llvm.org/doxygen/namespacellvm_1_1AA.html)); |

- [AA](https://llvm.org/doxygen/namespacellvm_1_1AA.html).registerFunctionAnalysis<[BasicAA](https://llvm.org/doxygen/classllvm_1_1BasicAA.html) \>();
- [AA](https://llvm.org/doxygen/namespacellvm_1_1AA.html).registerFunctionAnalysis<[ScopedNoAliasAA](https://llvm.org/doxygen/classllvm_1_1ScopedNoAliasAA.html) \>();
- [AA](https://llvm.org/doxygen/namespacellvm_1_1AA.html).registerFunctionAnalysis<[TypeBasedAA](https://llvm.org/doxygen/classllvm_1_1TypeBasedAA.html) \>();

| Subpipeline: if ([EnableGlobalAnalyses](https://llvm.org/doxygen/namespacellvm.html#a85baa9f8b9d7e23d9eb749c8f8202925)) |
| ------------------------------------------------------------ |
| [AA](https://llvm.org/doxygen/namespacellvm_1_1AA.html).registerModuleAnalysis<[GlobalsAA](https://llvm.org/doxygen/classllvm_1_1GlobalsAA.html) \>(); |

| Subpipeline: if (TM)                                         |
| ------------------------------------------------------------ |
| TM->registerDefaultAliasAnalyses([AA](https://llvm.org/doxygen/namespacellvm_1_1AA.html)); |



**End of addPostPGOLoopRotation Helper Function**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l02364](#1)

