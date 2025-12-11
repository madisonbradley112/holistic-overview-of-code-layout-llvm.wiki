# buildInlinerPipeline

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/IRPassImages/buildInlinerPipeline.png?raw=true" />

### Details

**Sub-pipeline to add inlining passes. [[1]](#1).**

| Subpipeline: if ([EnableGlobalAnalyses](https://llvm.org/doxygen/namespacellvm.html#a85baa9f8b9d7e23d9eb749c8f8202925)) |
| ------------------------------------------------------------ |
| MIWP.addModulePass([RequireAnalysisPass](https://llvm.org/doxygen/structllvm_1_1RequireAnalysisPass.html)()); |
| MIWP.addModulePass([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)([InvalidateAnalysisPass](https://llvm.org/doxygen/structllvm_1_1InvalidateAnalysisPass.html)<AAManager\>())); |

- MIWP.[addModulePass](https://llvm.org/doxygen/classllvm_1_1ModuleInlinerWrapperPass.html#a2b62feb6bba2102fd3de281a7bb39643)([RequireAnalysisPass](https://llvm.org/doxygen/structllvm_1_1RequireAnalysisPass.html)());

| Subpipeline: if ([AttributorRun](https://llvm.org/doxygen/namespacellvm.html#ae8aa4face98a935359ed33c992c4269e) & [AttributorRunOption::CGSCC](https://llvm.org/doxygen/namespacellvm.html#a51e547c2283920aa77da2650a8ee3a7aaa705a97e17b5651633fcbb938bb1f79f)) |
| ------------------------------------------------------------ |
| MainCGPipeline.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([AttributorCGSCCPass](https://llvm.org/doxygen/structllvm_1_1AttributorCGSCCPass.html)()); |

- MainCGPipeline.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PostOrderFunctionAttrsPass](https://llvm.org/doxygen/structllvm_1_1PostOrderFunctionAttrsPass.html)(/*SkipNonRecursive*/ true));

| Subpipeline: if (Level == [OptimizationLevel::O3](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a097296a5feaefc188dafa71b19204714)) |
| ------------------------------------------------------------ |
| MainCGPipeline.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ArgumentPromotionPass](https://llvm.org/doxygen/classllvm_1_1ArgumentPromotionPass.html)()); |

| Subpipeline: if (Level == [OptimizationLevel::O2](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a9c0836ff9219a0b737a11979991c3389) \|\| Level == [OptimizationLevel::O3](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a097296a5feaefc188dafa71b19204714)) |
| ------------------------------------------------------------ |
| MainCGPipeline.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([OpenMPOptCGSCCPass](https://llvm.org/doxygen/classllvm_1_1OpenMPOptCGSCCPass.html)([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950))); |

- [invokeCGSCCOptimizerLateEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a24bbb807c0f1667d9dca483258747a59)(MainCGPipeline, Level);
- MainCGPipeline.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createCGSCCToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a705c81498da25a438c1c2f8e802e6229)([buildFunctionSimplificationPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a9501d22da3319c387a0a617fc4ffcc31)(Level, [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950)),PTO.EagerlyInvalidateAnalyses, /*NoRerun=*/true));
- MainCGPipeline.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PostOrderFunctionAttrsPass](https://llvm.org/doxygen/structllvm_1_1PostOrderFunctionAttrsPass.html)());
- MainCGPipeline.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createCGSCCToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a705c81498da25a438c1c2f8e802e6229)([RequireAnalysisPass](https://llvm.org/doxygen/structllvm_1_1RequireAnalysisPass.html)<ShouldNotRunFunctionPassesAnalysis, Function\>()));

| Subpipeline: if ([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950) != [ThinOrFullLTOPhase::ThinLTOPreLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49ad94cc56b0a9155d607f2609b0f5c39d3)) |
| ------------------------------------------------------------ |
| MainCGPipeline.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CoroSplitPass](https://llvm.org/doxygen/structllvm_1_1CoroSplitPass.html)(Level != [OptimizationLevel::O0](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a6ca9e4f5478a77fa91fc56e1f1f6ba24))); |
| MainCGPipeline.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CoroAnnotationElidePass](https://llvm.org/doxygen/structllvm_1_1CoroAnnotationElidePass.html)()); |

- MIWP.addLateModulePass([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)(InvalidateAnalysisPass<ShouldNotRunFunctionPassesAnalysis\>()));

**End of buildInlinerPipeline Sub-Pipeline**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l00919](#1)

