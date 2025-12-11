# buildModuleOptimizationPipeline

**Builds the LLVM module optimization sub-pipeline included in the default module optimization pipelines (including O1, O2, O3, but not O0 due to being specific to optimization). It hosts information-destroying transformations, and cannot be repeatedly run on a module without leading to significantly increased code size or significantly reduced code growth [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/IRPassImages/buildModuleOptimizationPipeline.png?raw=true" />


### Details

| Subpipeline: if (RunPartialInlining)                         |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PartialInlinerPass](https://llvm.org/doxygen/classllvm_1_1PartialInlinerPass.html)()); |

| Subpipeline: if (!LTOPreLink)                                |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PartialInlinerPass](https://llvm.org/doxygen/classllvm_1_1PartialInlinerPass.html)()); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ReversePostOrderFunctionAttrsPass](https://llvm.org/doxygen/classllvm_1_1ReversePostOrderFunctionAttrsPass.html)());

| Subpipeline: if (!LTOPreLink && PGOOpt) && (PGOOpt->CSAction == [PGOOptions::CSIRInstr](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#acf3f319824303e495d7326e35538b250ad626f6abde9ca8fb0a8e97125114f11c)) |
| ------------------------------------------------------------ |
| addPGOInstrPasses(MPM, Level, /*RunProfileGen=*/true, /*IsCS=*/true, PGOOpt->AtomicCounterUpdate, PGOOpt->CSProfileGenFile, PGOOpt->ProfileRemappingFile); |

| Subpipeline: if (!LTOPreLink && PGOOpt) && (PGOOpt->CSAction == [PGOOptions::CSIRUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#acf3f319824303e495d7326e35538b250a0003b9f9d3be4b2a2bef9c7ceec1d77b)) |
| ------------------------------------------------------------ |
| addPGOInstrPasses(MPM, Level, /*RunProfileGen=*/false, /*IsCS=*/true, PGOOpt->AtomicCounterUpdate, PGOOpt->ProfileFile, PGOOpt->ProfileRemappingFile); |

| Subpipeline: if ([EnableGlobalAnalyses](https://llvm.org/doxygen/namespacellvm.html#a85baa9f8b9d7e23d9eb749c8f8202925)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([RecomputeGlobalsAAPass](https://llvm.org/doxygen/structllvm_1_1RecomputeGlobalsAAPass.html)()); |

-  [invokeOptimizerEarlyEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a17a17ea5b5ceb7624eec6f9dd79f36a4)(MPM, Level, LTOPhase);

| Subpipeline: if (! [isLTOPreLink](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#acaebc8d799e882b2896fcee54e070388)(LTOPhase)) |
| ------------------------------------------------------------ |
| OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([DropUnnecessaryAssumesPass](https://llvm.org/doxygen/structllvm_1_1DropUnnecessaryAssumesPass.html)()); |

| Subpipeline: if ([UseLoopVersioningLICM](https://llvm.org/doxygen/namespacellvm.html#aea3edea3e365464fe7d2d98a12188c56)) |
| ------------------------------------------------------------ |
| OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)([LoopVersioningLICMPass](https://llvm.org/doxygen/classllvm_1_1LoopVersioningLICMPass.html)())); |
| OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)([LICMPass](https://llvm.org/doxygen/classllvm_1_1LICMPass.html)(PTO.LicmMssaOptCap, PTO.LicmMssaNoAccForPromotionCap,/*AllowSpeculation=*/true),/*USeMemorySSA=*/true)); |

- OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([Float2IntPass](https://llvm.org/doxygen/classllvm_1_1Float2IntPass.html)());
- OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LowerConstantIntrinsicsPass](https://llvm.org/doxygen/structllvm_1_1LowerConstantIntrinsicsPass.html)());

| Subpipeline: if ([EnableMatrix](https://llvm.org/doxygen/namespacellvm.html#a1b884b5edce9e0b55d4a1fe319d54244)) |
| ------------------------------------------------------------ |
| OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LowerMatrixIntrinsicsPass](https://llvm.org/doxygen/classllvm_1_1LowerMatrixIntrinsicsPass.html)()); |
| OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([EarlyCSEPass](https://llvm.org/doxygen/structllvm_1_1EarlyCSEPass.html)()); |

| Subpipeline: if ([EnableCHR](https://llvm.org/doxygen/namespacellvm.html#ac48a6c7ce5fadb97a52c1f8e424bdf1a) && Level == [OptimizationLevel::O3](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a097296a5feaefc188dafa71b19204714)) |
| ------------------------------------------------------------ |
| OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ControlHeightReductionPass](https://llvm.org/doxygen/classllvm_1_1ControlHeightReductionPass.html)()); |

- [invokeVectorizerStartEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a1bd4ee77dc2e2e93591e982a816ffe44)(OptimizePM, Level);
- LPM.addPass([LoopRotatePass](https://llvm.org/doxygen/classllvm_1_1LoopRotatePass.html)([EnableLoopHeaderDuplication](https://llvm.org/doxygen/namespacellvm.html#a125c46f62586d0014371f32d1939f9d6) \|| Level != [OptimizationLevel::Oz](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a1e916712888d6a2d3952834c126460e7), LTOPreLink));
- LPM.addPass([LoopDeletionPass](https://llvm.org/doxygen/classllvm_1_1LoopDeletionPass.html)());

| Subpipeline: if (PTO.LoopInterchange)                        |
| ------------------------------------------------------------ |
| LPM.addPass([LoopInterchangePass](https://llvm.org/doxygen/structllvm_1_1LoopInterchangePass.html)()); |

- OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)(std::move(LPM), /*UseMemorySSA=*/false));

| Subpipeline:  if (PTO.LoopFusion)                            |
| ------------------------------------------------------------ |
| OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LoopFusePass](https://llvm.org/doxygen/classllvm_1_1LoopFusePass.html)()); |

- OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LoopDistributePass](https://llvm.org/doxygen/classllvm_1_1LoopDistributePass.html)());
- OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([InjectTLIMappings](https://llvm.org/doxygen/classllvm_1_1InjectTLIMappings.html)());
- addVectorPasses(Level, OptimizePM, /* IsFullLTO */ false);
- [invokeVectorizerEndEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a875ab96deb3d2924beb8d92734de7fc6)(OptimizePM, Level);
- OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LoopSinkPass](https://llvm.org/doxygen/classllvm_1_1LoopSinkPass.html)());
- OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([InstSimplifyPass](https://llvm.org/doxygen/classllvm_1_1InstSimplifyPass.html)());
- OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([DivRemPairsPass](https://llvm.org/doxygen/structllvm_1_1DivRemPairsPass.html)());
- OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([TailCallElimPass](https://llvm.org/doxygen/classllvm_1_1TailCallElimPass.html)(/*UpdateFunctionEntryCount=*/isInstrumentedPGOUse()));
- OptimizePM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SimplifyCFGPass](https://llvm.org/doxygen/classllvm_1_1SimplifyCFGPass.html)([SimplifyCFGOptions](https://llvm.org/doxygen/structllvm_1_1SimplifyCFGOptions.html)().convertSwitchRangeToICmp(true).convertSwitchToArithmetic(true).speculateUnpredictables(true).hoistLoadsStoresWithCondFaulting(true)));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)(std::move(OptimizePM),PTO.EagerlyInvalidateAnalyses));
- [invokeOptimizerLastEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#af2f3b63161e415605292b1cc40b08ac1)(MPM, Level, LTOPhase);

| Subpipeline:  if ([EnableHotColdSplit](https://llvm.org/doxygen/namespacellvm.html#aa609be5918d238947e1786bfd4d51ae8) && !LTOPreLink) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([HotColdSplittingPass](https://llvm.org/doxygen/classllvm_1_1HotColdSplittingPass.html)()); |

| Subpipeline: if ([EnableIROutliner](https://llvm.org/doxygen/namespacellvm.html#ae6dc1bbd4535d870f789828e2d78da6c)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([IROutlinerPass](https://llvm.org/doxygen/classllvm_1_1IROutlinerPass.html)()); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GlobalDCEPass](https://llvm.org/doxygen/classllvm_1_1GlobalDCEPass.html)());
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ConstantMergePass](https://llvm.org/doxygen/classllvm_1_1ConstantMergePass.html)());

| Subpipeline: if (PTO.MergeFunctions)                         |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([MergeFunctionsPass](https://llvm.org/doxygen/classllvm_1_1MergeFunctionsPass.html)()); |

| Subpipeline: if (PTO.CallGraphProfile && !LTOPreLink)        |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CGProfilePass](https://llvm.org/doxygen/classllvm_1_1CGProfilePass.html)([isLTOPostLink](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#af52d4b642eb39dda80819acbd50717a3)(LTOPhase))); |

| Subpipeline: if (!LTOPreLink)                                |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([RelLookupTableConverterPass](https://llvm.org/doxygen/classllvm_1_1RelLookupTableConverterPass.html)()); |

**End of buildModuleOptimizationPipeline**



## References

[1] [https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#adf20f88f2a71fd5cd08708b9da72979a](#1)







