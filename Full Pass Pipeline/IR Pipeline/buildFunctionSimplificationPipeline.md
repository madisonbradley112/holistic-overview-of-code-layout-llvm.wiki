# buildFunctionSimplificationPipeline

**Builds the function simplification pipeline used in non-O1 and non-O0 optimization pipelines [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/IRPassImages/buildFunctionSimplificationPipeline.png?raw=true" />

### Details

| Subpipeline: if (Level.getSpeedupLevel() == 1)               |
| ------------------------------------------------------------ |
| buildO1FunctionSimplificationPipeline(Level, [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950)); |
| **If Level.getSpeedupLevel() == 1, pipeline ends here.**     |

| Subpipeline: if (AreStatisticsEnabled())                     |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CountVisitsPass](https://llvm.org/doxygen/structllvm_1_1CountVisitsPass.html)()); |

-  FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SROAPass](https://llvm.org/doxygen/classllvm_1_1SROAPass.html)([SROAOptions::ModifyCFG](https://llvm.org/doxygen/namespacellvm.html#af4e437674a39417056e3028415053139acaaa9d6e801d3edf358e569e31d9f59c)));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([EarlyCSEPass](https://llvm.org/doxygen/structllvm_1_1EarlyCSEPass.html)(true /* Enable mem-ssa. */));

| Subpipeline: if (EnableKnowledgeRetention)                   |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([AssumeSimplifyPass](https://llvm.org/doxygen/structllvm_1_1AssumeSimplifyPass.html)()); |

| Subpipeline: if (EnableGVNHoist)                             |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GVNHoistPass](https://llvm.org/doxygen/structllvm_1_1GVNHoistPass.html)()); |

| Subpipeline: if (EnableGVNSink)                              |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GVNSinkPass](https://llvm.org/doxygen/structllvm_1_1GVNSinkPass.html)()); |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SimplifyCFGPass](https://llvm.org/doxygen/classllvm_1_1SimplifyCFGPass.html)([SimplifyCFGOptions](https://llvm.org/doxygen/structllvm_1_1SimplifyCFGOptions.html)().convertSwitchRangeToICmp(true))); |

- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SpeculativeExecutionPass](https://llvm.org/doxygen/classllvm_1_1SpeculativeExecutionPass.html)(/* OnlyIfDivergentTarget =*/true));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([JumpThreadingPass](https://llvm.org/doxygen/classllvm_1_1JumpThreadingPass.html)());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CorrelatedValuePropagationPass](https://llvm.org/doxygen/structllvm_1_1CorrelatedValuePropagationPass.html)());

| Subpipeline: if ([EnableJumpTableToSwitch](https://llvm.org/doxygen/namespacellvm.html#a0c55ebcd5fa4b9d8dee3b462b2f27ca6)) |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([JumpTableToSwitchPass](https://llvm.org/doxygen/classllvm_1_1JumpTableToSwitchPass.html)(/*InLTO=*/[Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950) == [ThinOrFullLTOPhase::ThinLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a5c0973ae3fdda34daff394f30f81f19b) \|\|[Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950) == [ThinOrFullLTOPhase::FullLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a7757dfb07e9ac64f8c7076644e2deac1))); |

- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SimplifyCFGPass](https://llvm.org/doxygen/classllvm_1_1SimplifyCFGPass.html)([SimplifyCFGOptions](https://llvm.org/doxygen/structllvm_1_1SimplifyCFGOptions.html)().convertSwitchRangeToICmp(true)));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([InstCombinePass](https://llvm.org/doxygen/classllvm_1_1InstCombinePass.html)());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([AggressiveInstCombinePass](https://llvm.org/doxygen/classllvm_1_1AggressiveInstCombinePass.html)());

| Subpipeline: if (!Level.isOptimizingForSize())               |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LibCallsShrinkWrapPass](https://llvm.org/doxygen/classllvm_1_1LibCallsShrinkWrapPass.html)()); |

- [invokePeepholeEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a992749181a4f666d5192eda4300b70cc)(FPM, Level);

| Subpipeline: if (PGOOpt && PGOOpt->Action == [PGOOptions::IRUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a0c03d67d2ee41484066dade662f2fca5) && !Level.isOptimizingForSize()) |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PGOMemOPSizeOpt](https://llvm.org/doxygen/classllvm_1_1PGOMemOPSizeOpt.html)()); |

- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([TailCallElimPass](https://llvm.org/doxygen/classllvm_1_1TailCallElimPass.html)(/*UpdateFunctionEntryCount=*/isInstrumentedPGOUse()));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SimplifyCFGPass](https://llvm.org/doxygen/classllvm_1_1SimplifyCFGPass.html)([SimplifyCFGOptions](https://llvm.org/doxygen/structllvm_1_1SimplifyCFGOptions.html)().convertSwitchRangeToICmp(true)));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ReassociatePass](https://llvm.org/doxygen/classllvm_1_1ReassociatePass.html)());

| Subpipeline: if ([EnableConstraintElimination](https://llvm.org/doxygen/namespacellvm.html#a6319337be6e7b580d003a200c11d9ab6)) |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ConstraintEliminationPass](https://llvm.org/doxygen/classllvm_1_1ConstraintEliminationPass.html)()); |

- LPM1.addPass([LoopInstSimplifyPass](https://llvm.org/doxygen/classllvm_1_1LoopInstSimplifyPass.html)());
- LPM1.addPass([LoopSimplifyCFGPass](https://llvm.org/doxygen/classllvm_1_1LoopSimplifyCFGPass.html)());
- LPM1.addPass([LICMPass](https://llvm.org/doxygen/classllvm_1_1LICMPass.html)(PTO.LicmMssaOptCap, PTO.LicmMssaNoAccForPromotionCap,/*AllowSpeculation=*/false));
- LPM1.addPass([LoopRotatePass](https://llvm.org/doxygen/classllvm_1_1LoopRotatePass.html)([EnableLoopHeaderDuplication](https://llvm.org/doxygen/namespacellvm.html#a125c46f62586d0014371f32d1939f9d6) ||Level != [OptimizationLevel::Oz](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a1e916712888d6a2d3952834c126460e7),[isLTOPreLink](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#acaebc8d799e882b2896fcee54e070388)([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950))));
- LPM1.addPass([LICMPass](https://llvm.org/doxygen/classllvm_1_1LICMPass.html)(PTO.LicmMssaOptCap, PTO.LicmMssaNoAccForPromotionCap,/*AllowSpeculation=*/true));
- LPM1.addPass([SimpleLoopUnswitchPass](https://llvm.org/doxygen/classllvm_1_1SimpleLoopUnswitchPass.html)(/* NonTrivial */ Level == [OptimizationLevel::O3](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a097296a5feaefc188dafa71b19204714)));

| Subpipeline: if ([EnableLoopFlatten](https://llvm.org/doxygen/namespacellvm.html#a433d106c0cf55213721faf7a87c9aff8)) |
| ------------------------------------------------------------ |
| LPM1.addPass([LoopFlattenPass](https://llvm.org/doxygen/classllvm_1_1LoopFlattenPass.html)()); |

- LPM2.addPass([LoopIdiomRecognizePass](https://llvm.org/doxygen/classllvm_1_1LoopIdiomRecognizePass.html)());
- LPM2.addPass([IndVarSimplifyPass](https://llvm.org/doxygen/classllvm_1_1IndVarSimplifyPass.html)());
- ExtraPasses.[addPass](https://llvm.org/doxygen/classllvm_1_1ExtraLoopPassManager.html#a1318d1386fce979589897f80c46f6102)([SimpleLoopUnswitchPass](https://llvm.org/doxygen/classllvm_1_1SimpleLoopUnswitchPass.html)(/* NonTrivial */ Level ==[OptimizationLevel::O3](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a097296a5feaefc188dafa71b19204714)));
- LPM2.addPass(std::move(ExtraPasses));
- [invokeLateLoopOptimizationsEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#ac2b1153446499aae16b90ea6bda946e4)(LPM2, Level);
- LPM2.addPass([LoopDeletionPass](https://llvm.org/doxygen/classllvm_1_1LoopDeletionPass.html)());

| Subpipeline: if ([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950) != [ThinOrFullLTOPhase::ThinLTOPreLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49ad94cc56b0a9155d607f2609b0f5c39d3) \|\| !PGOOpt \|\| PGOOpt->Action != [PGOOptions::SampleUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a9cbf1cb1b0731fc75926a6930592968a)) |
| ------------------------------------------------------------ |
| LPM2.addPass([LoopFullUnrollPass](https://llvm.org/doxygen/classllvm_1_1LoopFullUnrollPass.html)(Level.getSpeedupLevel(),/* OnlyWhenForced= */ !PTO.LoopUnrolling,PTO.ForgetAllSCEVInLoopUnroll)); |

- [invokeLoopOptimizerEndEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#aa30bda56b0554c3925dba6626fd9fff6)(LPM2, Level);
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)(std::move(LPM1),/*UseMemorySSA=*/true));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SimplifyCFGPass](https://llvm.org/doxygen/classllvm_1_1SimplifyCFGPass.html)([SimplifyCFGOptions](https://llvm.org/doxygen/structllvm_1_1SimplifyCFGOptions.html)().convertSwitchRangeToICmp(true)));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([InstCombinePass](https://llvm.org/doxygen/classllvm_1_1InstCombinePass.html)());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)(std::move(LPM2),/*UseMemorySSA=*/false));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SROAPass](https://llvm.org/doxygen/classllvm_1_1SROAPass.html)([SROAOptions::ModifyCFG](https://llvm.org/doxygen/namespacellvm.html#af4e437674a39417056e3028415053139acaaa9d6e801d3edf358e569e31d9f59c)));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([VectorCombinePass](https://llvm.org/doxygen/classllvm_1_1VectorCombinePass.html)(/*TryEarlyFoldsOnly=*/true));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([MergedLoadStoreMotionPass](https://llvm.org/doxygen/classllvm_1_1MergedLoadStoreMotionPass.html)());

| Subpipeline: if ([RunNewGVN](https://llvm.org/doxygen/namespacellvm.html#a02d5919dbfcf1efa505224c36ae070e9)) |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([NewGVNPass](https://llvm.org/doxygen/classllvm_1_1NewGVNPass.html)()); |

| Subpipeline: if (\![RunNewGVN](https://llvm.org/doxygen/namespacellvm.html#a02d5919dbfcf1efa505224c36ae070e9)) |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GVNPass](https://llvm.org/doxygen/classllvm_1_1GVNPass.html)()); |

- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SCCPPass](https://llvm.org/doxygen/classllvm_1_1SCCPPass.html)());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([BDCEPass](https://llvm.org/doxygen/structllvm_1_1BDCEPass.html)());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([InstCombinePass](https://llvm.org/doxygen/classllvm_1_1InstCombinePass.html)());
- [invokePeepholeEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a992749181a4f666d5192eda4300b70cc)(FPM, Level);

| Subpipeline: if ([EnableDFAJumpThreading](https://llvm.org/doxygen/namespacellvm.html#a87701db9dadd686e5f95647b6bd22ffd)) |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([DFAJumpThreadingPass](https://llvm.org/doxygen/structllvm_1_1DFAJumpThreadingPass.html)()); |

-  FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([JumpThreadingPass](https://llvm.org/doxygen/classllvm_1_1JumpThreadingPass.html)());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CorrelatedValuePropagationPass](https://llvm.org/doxygen/structllvm_1_1CorrelatedValuePropagationPass.html)());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ADCEPass](https://llvm.org/doxygen/structllvm_1_1ADCEPass.html)());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([MemCpyOptPass](https://llvm.org/doxygen/classllvm_1_1MemCpyOptPass.html)());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([DSEPass](https://llvm.org/doxygen/classllvm_1_1DSEPass.html)());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([MoveAutoInitPass](https://llvm.org/doxygen/classllvm_1_1MoveAutoInitPass.html)());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)([LICMPass](https://llvm.org/doxygen/classllvm_1_1LICMPass.html)(PTO.LicmMssaOptCap, PTO.LicmMssaNoAccForPromotionCap,/*AllowSpeculation=*/true),/*UseMemorySSA=*/true));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CoroElidePass](https://llvm.org/doxygen/structllvm_1_1CoroElidePass.html)());
- [invokeScalarOptimizerLateEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a2e0e9b1cc99f7bbf615c9a7513938a0c)(FPM, Level);
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SimplifyCFGPass](https://llvm.org/doxygen/classllvm_1_1SimplifyCFGPass.html)([SimplifyCFGOptions](https://llvm.org/doxygen/structllvm_1_1SimplifyCFGOptions.html)().convertSwitchRangeToICmp(true).convertSwitchToArithmetic(true).hoistCommonInsts(true).sinkCommonInsts(true)));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([InstCombinePass](https://llvm.org/doxygen/classllvm_1_1InstCombinePass.html)());
- [invokePeepholeEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a992749181a4f666d5192eda4300b70cc)(FPM, Level);

**End of buildFunctionSimplificationPipeline sub-pipeline**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l00569](#1)

