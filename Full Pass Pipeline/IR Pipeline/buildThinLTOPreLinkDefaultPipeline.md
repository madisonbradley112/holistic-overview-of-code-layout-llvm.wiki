# buildThinLTOPreLinkDefaultPipeline

**Build the thin pre-link link-time optimization pipeline [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/IRPassImages/buildThinLTOPreLinkDefaultPipeline.png?raw=true" />

### Details

| Subpipeline: if (Level == [OptimizationLevel::O0](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a6ca9e4f5478a77fa91fc56e1f1f6ba24)) |
| ------------------------------------------------------------ |
| [buildO0DefaultPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a94e03b8856e739853a1419da126f1758)(Level, [ThinOrFullLTOPhase::ThinLTOPreLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49ad94cc56b0a9155d607f2609b0f5c39d3)); |
| **If optimization level = O0, buildThinLTOPreLinkDefaultPipeline ends here.** |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([Annotation2MetadataPass](https://llvm.org/doxygen/structllvm_1_1Annotation2MetadataPass.html)());
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ForceFunctionAttrsPass](https://llvm.org/doxygen/structllvm_1_1ForceFunctionAttrsPass.html)());

| Subpipeline: if (PGOOpt && PGOOpt->DebugInfoForProfiling)    |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)([AddDiscriminatorsPass](https://llvm.org/doxygen/classllvm_1_1AddDiscriminatorsPass.html)())); |

- [invokePipelineStartEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a7be5d1c757e25b6be1bd5634f159ceab)(MPM, Level);
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildModuleSimplificationPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#ad6f258d31ffa2d2e4dfaf990ba596d0d)(Level, [ThinOrFullLTOPhase::ThinLTOPreLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49ad94cc56b0a9155d607f2609b0f5c39d3)));

| Subpipeline: if (\![UseCtxProfile](https://llvm.org/doxygen/namespacellvm.html#a35b0248358fffb691a8404695d9ee0c1).empty()) |
| ------------------------------------------------------------ |
| addRequiredLTOPreLinkPasses(MPM);                            |
| **If \![UseCtxProfile](https://llvm.org/doxygen/namespacellvm.html#a35b0248358fffb691a8404695d9ee0c1).empty(), buildThinLTOPreLinkDefaultPipeline ends here.** |

| Subpipeline: if ([RunPartialInlining](https://llvm.org/doxygen/namespacellvm.html#a0e1261316989c3937392cf73ff850c58)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PartialInlinerPass](https://llvm.org/doxygen/classllvm_1_1PartialInlinerPass.html)()); |

| Subpipeline: if (PGOOpt && PGOOpt->PseudoProbeForProfiling && PGOOpt->Action == [PGOOptions::SampleUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a9cbf1cb1b0731fc75926a6930592968a)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PseudoProbeUpdatePass](https://llvm.org/doxygen/classllvm_1_1PseudoProbeUpdatePass.html)()); |

- [invokeOptimizerEarlyEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a17a17ea5b5ceb7624eec6f9dd79f36a4)(MPM, Level, /*Phase=*/[ThinOrFullLTOPhase::ThinLTOPreLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49ad94cc56b0a9155d607f2609b0f5c39d3));
- [invokeOptimizerLastEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#af2f3b63161e415605292b1cc40b08ac1)(MPM, Level, /*Phase=*/[ThinOrFullLTOPhase::ThinLTOPreLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49ad94cc56b0a9155d607f2609b0f5c39d3));
- [addAnnotationRemarksPass](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#a38315765eaec2665ca76556b908a593d)(MPM);
- addRequiredLTOPreLinkPasses(MPM); 

**End of buildThinLTOPreLinkDefaultPipeline Helper Function**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l01753](#1)

