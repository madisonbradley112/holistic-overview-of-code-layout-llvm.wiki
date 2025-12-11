# buildO1FunctionSimplificationPipeline

**Builds the function simplification pipeline used in the O1 optimization pipeline [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/IRPassImages/buildO1FunctionSimplificationPipeline.png?raw=true" />


### Details

| Subpipeline: if (AreStatisticsEnabled())                     |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(CountVisitsPass()); |

- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(SROAPass([SROAOptions::ModifyCFG](https://llvm.org/doxygen/namespacellvm.html#af4e437674a39417056e3028415053139acaaa9d6e801d3edf358e569e31d9f59c)));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(EarlyCSEPass(true /* Enable mem-ssa. */));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(SimplifyCFGPass(SimplifyCFGOptions().convertSwitchRangeToICmp(true)));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(InstCombinePass());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(LibCallsShrinkWrapPass());
- [invokePeepholeEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a992749181a4f666d5192eda4300b70cc)(FPM, Level);
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(SimplifyCFGPass(SimplifyCFGOptions().convertSwitchRangeToICmp(true)));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(ReassociatePass());
- LPM1.addPass(LoopInstSimplifyPass());
- LPM1.addPass(LoopSimplifyCFGPass());
- LPM1.addPass(LICMPass(PTO.LicmMssaOptCap, PTO.LicmMssaNoAccForPromotionCap, /*AllowSpeculation=*/false));
- LPM1.addPass(LoopRotatePass(/* Disable header duplication */ true, [isLTOPreLink](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#acaebc8d799e882b2896fcee54e070388)([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950))));
- LPM1.addPass(LICMPass(PTO.LicmMssaOptCap, PTO.LicmMssaNoAccForPromotionCap,/*AllowSpeculation=*/true));
- LPM1.addPass(SimpleLoopUnswitchPass());

| Subpipeline: if (EnableLoopFlatten) |
| ----------------------------------- |
| LPM1.addPass(LoopFlattenPass());    |

- LPM2.addPass(LoopIdiomRecognizePass());
- LPM2.addPass(IndVarSimplifyPass());
- [invokeLateLoopOptimizationsEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#ac2b1153446499aae16b90ea6bda946e4)(LPM2, Level);
- LPM2.addPass(LoopDeletionPass());

| Subpipeline: if ([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950) != [ThinOrFullLTOPhase::ThinLTOPreLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49ad94cc56b0a9155d607f2609b0f5c39d3) \|\| !PGOOpt \|\| PGOOpt->Action != [PGOOptions::SampleUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a9cbf1cb1b0731fc75926a6930592968a)) |
| ------------------------------------------------------------ |
| LPM2.addPass(LoopFullUnrollPass([Level](https://llvm.org/doxygen/namespacellvm_1_1PICLevel.html#a66ddbf1bb21f90ddc44260d1ca677b6b).getSpeedupLevel(),/* OnlyWhenForced= */ !PTO.LoopUnrolling,PTO.ForgetAllSCEVInLoopUnroll)); |

- [invokeLoopOptimizerEndEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#aa30bda56b0554c3925dba6626fd9fff6)(LPM2, Level);
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)(std::move(LPM1),/*UseMemorySSA=*/true));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(SimplifyCFGPass(SimplifyCFGOptions().convertSwitchRangeToICmp(true)));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(InstCombinePass());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)(std::move(LPM2),/*UseMemorySSA=*/false));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(SROAPass([SROAOptions::ModifyCFG](https://llvm.org/doxygen/namespacellvm.html#af4e437674a39417056e3028415053139acaaa9d6e801d3edf358e569e31d9f59c)));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(MemCpyOptPass());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(SCCPPass());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(BDCEPass());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(InstCombinePass());
- [invokePeepholeEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a992749181a4f666d5192eda4300b70cc)(FPM, Level);
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(CoroElidePass());
- [invokeScalarOptimizerLateEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a2e0e9b1cc99f7bbf615c9a7513938a0c)(FPM, Level);
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(ADCEPass());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(SimplifyCFGPass(SimplifyCFGOptions().convertSwitchRangeToICmp(true)));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(InstCombinePass());
- [invokePeepholeEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a992749181a4f666d5192eda4300b70cc)(FPM, Level);

**End of buildO1FunctionSimplificationPipeline sub-pipeline**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l00434](#1)

