# buildModuleInlinerPipeline

**Sub-pipeline to add module inlining passes. [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/IRPassImages/buildModuleInlinerPipeline.png?raw=true" />


### Details

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ModuleInlinerPass](https://llvm.org/doxygen/classllvm_1_1ModuleInlinerPass.html)(IP, [UseInlineAdvisor](https://llvm.org/doxygen/namespacellvm.html#a48b65c922f69d3d7f0ed90167cbeca8d), [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950)));

| Subpipeline: if (\![UseCtxProfile](https://llvm.org/doxygen/namespacellvm.html#a35b0248358fffb691a8404695d9ee0c1).empty() && [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950) == [ThinOrFullLTOPhase::ThinLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a5c0973ae3fdda34daff394f30f81f19b)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GlobalOptPass](https://llvm.org/doxygen/classllvm_1_1GlobalOptPass.html)()); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GlobalDCEPass](https://llvm.org/doxygen/classllvm_1_1GlobalDCEPass.html)()); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PGOCtxProfFlatteningPass](https://llvm.org/doxygen/classllvm_1_1PGOCtxProfFlatteningPass.html)(/*IsPreThinlink=*/false)); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)([buildFunctionSimplificationPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a9501d22da3319c387a0a617fc4ffcc31)(Level, [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950)),PTO.EagerlyInvalidateAnalyses));

| Subpipeline: if ([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950) != [ThinOrFullLTOPhase::ThinLTOPreLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49ad94cc56b0a9155d607f2609b0f5c39d3)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToPostOrderCGSCCPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6383dc1a150ac7cd92979a80681a71af)([CoroSplitPass](https://llvm.org/doxygen/structllvm_1_1CoroSplitPass.html)(Level != [OptimizationLevel::O0](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a6ca9e4f5478a77fa91fc56e1f1f6ba24)))); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToPostOrderCGSCCPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6383dc1a150ac7cd92979a80681a71af)([CoroAnnotationElidePass](https://llvm.org/doxygen/structllvm_1_1CoroAnnotationElidePass.html)())); |

**End of buildModuleInlinerPipeline Sub-Pipeline**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l01018](#1)

