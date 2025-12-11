# buildPerModuleDefaultPipeline

**Builds the default optimization pipeline. Does not include LTO, only per-module optimizations. Corresponds to -O1, O2, O3  [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/IRPassImages/buildPerModuleDefaultPipeline.png?raw=true" />

### Details

| Subpipeline: if (Level == [OptimizationLevel::O0](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a6ca9e4f5478a77fa91fc56e1f1f6ba24)) |
| ------------------------------------------------------------ |
| [buildO0DefaultPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a94e03b8856e739853a1419da126f1758)(Level, [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950)); |
| **If optimization level = O0, buildPerModuleDefaultPipeline ends here.** |

| Subpipeline: if ([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950) == [ThinOrFullLTOPhase::None](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([MemProfRemoveInfo](https://llvm.org/doxygen/classllvm_1_1MemProfRemoveInfo.html)()); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([Annotation2MetadataPass](https://llvm.org/doxygen/structllvm_1_1Annotation2MetadataPass.html)());
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ForceFunctionAttrsPass](https://llvm.org/doxygen/structllvm_1_1ForceFunctionAttrsPass.html)());

| Subpipeline: if (PGOOpt && PGOOpt->DebugInfoForProfiling)    |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)([AddDiscriminatorsPass](https://llvm.org/doxygen/classllvm_1_1AddDiscriminatorsPass.html)())); |

- [invokePipelineStartEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a7be5d1c757e25b6be1bd5634f159ceab)(MPM, Level);
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildModuleSimplificationPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#ad6f258d31ffa2d2e4dfaf990ba596d0d)(Level, [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950)));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildModuleOptimizationPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#adf20f88f2a71fd5cd08708b9da72979a)(Level, [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950)));

| Subpipeline: if (PGOOpt && PGOOpt->PseudoProbeForProfiling && PGOOpt->Action == [PGOOptions::SampleUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a9cbf1cb1b0731fc75926a6930592968a)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PseudoProbeUpdatePass](https://llvm.org/doxygen/classllvm_1_1PseudoProbeUpdatePass.html)()); |

- [addAnnotationRemarksPass](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#a38315765eaec2665ca76556b908a593d)(MPM);

| Subpipeline: if ([isLTOPreLink](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#acaebc8d799e882b2896fcee54e070388)([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950))) |
| ------------------------------------------------------------ |
| addRequiredLTOPreLinkPasses(MPM);                            |

**End of buildPerModuleDefaultPipeline**



## References

[1] [https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a546f4259efb4e1629d1d14b8757c52c4](#1)









