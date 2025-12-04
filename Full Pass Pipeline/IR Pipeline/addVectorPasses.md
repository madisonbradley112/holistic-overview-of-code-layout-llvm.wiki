# addVectorPasses

**Helper function to add vector-related passes to the optimization pipelines (eg. loop vectorization) [[1]](#1).**


### Overview

<img width="1112" height="3206" alt="graphviz-25" src="https://github.com/user-attachments/assets/406254e5-ea6b-4355-bf14-adc1d94900a9" />


### Details

- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LoopVectorizePass](https://llvm.org/doxygen/structllvm_1_1LoopVectorizePass.html)([LoopVectorizeOptions](https://llvm.org/doxygen/structllvm_1_1LoopVectorizeOptions.html)(!PTO.[LoopInterleaving](https://llvm.org/doxygen/classllvm_1_1PipelineTuningOptions.html#aca24b802a8802101b5f43ca52ae51c54), !PTO.[LoopVectorization](https://llvm.org/doxygen/classllvm_1_1PipelineTuningOptions.html#af94d30491218ab25314dbff8123a9de7))));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([InferAlignmentPass](https://llvm.org/doxygen/structllvm_1_1InferAlignmentPass.html)());

| Subpipeline: if (IsFullLTO) && ([EnableUnrollAndJam](https://llvm.org/doxygen/namespacellvm.html#a4e85578ff890e27f1dad6c4fcb17f6c6) && PTO.[LoopUnrolling](https://llvm.org/doxygen/classllvm_1_1PipelineTuningOptions.html#af5b2b612c2769e79040e34bc4be7a77f)) |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)([LoopUnrollAndJamPass](https://llvm.org/doxygen/classllvm_1_1LoopUnrollAndJamPass.html)(Level.getSpeedupLevel()))); |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LoopUnrollPass](https://llvm.org/doxygen/classllvm_1_1LoopUnrollPass.html)([LoopUnrollOptions](https://llvm.org/doxygen/structllvm_1_1LoopUnrollOptions.html)(Level.getSpeedupLevel(), /*OnlyWhenForced=*/!PTO.[LoopUnrolling](https://llvm.org/doxygen/classllvm_1_1PipelineTuningOptions.html#af5b2b612c2769e79040e34bc4be7a77f), PTO.[ForgetAllSCEVInLoopUnroll](https://llvm.org/doxygen/classllvm_1_1PipelineTuningOptions.html#ac4261b710708d3ffd351693d268dbc2b)))); |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([WarnMissedTransformationsPass](https://llvm.org/doxygen/classllvm_1_1WarnMissedTransformationsPass.html)()); |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SROAPass](https://llvm.org/doxygen/classllvm_1_1SROAPass.html)([SROAOptions::PreserveCFG](https://llvm.org/doxygen/namespacellvm.html#af4e437674a39417056e3028415053139a83b74c73aa3a3ef410382d9d1b4298a7))); |

| Subpipeline: if (IsFullLTO) && !([EnableUnrollAndJam](https://llvm.org/doxygen/namespacellvm.html#a4e85578ff890e27f1dad6c4fcb17f6c6) && PTO.[LoopUnrolling](https://llvm.org/doxygen/classllvm_1_1PipelineTuningOptions.html#af5b2b612c2769e79040e34bc4be7a77f)) |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LoopUnrollPass](https://llvm.org/doxygen/classllvm_1_1LoopUnrollPass.html)([LoopUnrollOptions](https://llvm.org/doxygen/structllvm_1_1LoopUnrollOptions.html)(Level.getSpeedupLevel(), /*OnlyWhenForced=*/!PTO.[LoopUnrolling](https://llvm.org/doxygen/classllvm_1_1PipelineTuningOptions.html#af5b2b612c2769e79040e34bc4be7a77f), PTO.[ForgetAllSCEVInLoopUnroll](https://llvm.org/doxygen/classllvm_1_1PipelineTuningOptions.html#ac4261b710708d3ffd351693d268dbc2b)))); |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([WarnMissedTransformationsPass](https://llvm.org/doxygen/classllvm_1_1WarnMissedTransformationsPass.html)()); |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SROAPass](https://llvm.org/doxygen/classllvm_1_1SROAPass.html)([SROAOptions::PreserveCFG](https://llvm.org/doxygen/namespacellvm.html#af4e437674a39417056e3028415053139a83b74c73aa3a3ef410382d9d1b4298a7))); |

| Subpipeline: if !(IsFullLTO)                                 |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LoopLoadEliminationPass](https://llvm.org/doxygen/structllvm_1_1LoopLoadEliminationPass.html)()); |

- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(InstCombinePass());

| Subpipeline: if ([Level](https://llvm.org/doxygen/namespacellvm_1_1PICLevel.html#a66ddbf1bb21f90ddc44260d1ca677b6b).getSpeedupLevel() > 1 && [ExtraVectorizerPasses](https://llvm.org/doxygen/namespacellvm.html#aa2b60a150b55c32f142ea39b30a7905c)) |
| ------------------------------------------------------------ |
| ExtraPasses.[addPass](https://llvm.org/doxygen/classllvm_1_1ExtraFunctionPassManager.html#a5b88d11caabf501d62f1acdb5a4f5377)(EarlyCSEPass()); |
| ExtraPasses.[addPass](https://llvm.org/doxygen/classllvm_1_1ExtraFunctionPassManager.html#a5b88d11caabf501d62f1acdb5a4f5377)(CorrelatedValuePropagationPass()); |
| ExtraPasses.[addPass](https://llvm.org/doxygen/classllvm_1_1ExtraFunctionPassManager.html#a5b88d11caabf501d62f1acdb5a4f5377)(InstCombinePass()); |
| LPM.addPass(LICMPass(PTO.LicmMssaOptCap, PTO.LicmMssaNoAccForPromotionCap,/*AllowSpeculation=*/true)); |
| LPM.addPass(SimpleLoopUnswitchPass(/* NonTrivial */ Level == [OptimizationLevel::O3](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a097296a5feaefc188dafa71b19204714))); |
| ExtraPasses.[addPass](https://llvm.org/doxygen/classllvm_1_1ExtraFunctionPassManager.html#a5b88d11caabf501d62f1acdb5a4f5377)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)(std::move(LPM), /*UseMemorySSA=*/true)); |
| ExtraPasses.[addPass](https://llvm.org/doxygen/classllvm_1_1ExtraFunctionPassManager.html#a5b88d11caabf501d62f1acdb5a4f5377)(SimplifyCFGPass(SimplifyCFGOptions().convertSwitchRangeToICmp(true))); |
| ExtraPasses.[addPass](https://llvm.org/doxygen/classllvm_1_1ExtraFunctionPassManager.html#a5b88d11caabf501d62f1acdb5a4f5377)(InstCombinePass()); |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(std::move(ExtraPasses)); |

- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(SimplifyCFGPass(SimplifyCFGOptions().forwardSwitchCondToPhi(true).convertSwitchRangeToICmp(true).convertSwitchToArithmetic(true).convertSwitchToLookupTable(true).needCanonicalLoops(false).hoistCommonInsts(true).sinkCommonInsts(true)));

| Subpipeline: if (IsFullLTO)                                  |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(SCCPPass()); |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(InstCombinePass()); |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(BDCEPass()); |

| Subpipeline: if (PTO.SLPVectorization)                       |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(SLPVectorizerPass()); |

| Subpipeline: if (PTO.SLPVectorization && Level.getSpeedupLevel() > 1 && ExtraVectorizerPasses) |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(EarlyCSEPass()); |

- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(VectorCombinePass());

| Subpipeline: if (!IsFullLTO)                                 |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(InstCombinePass()); |

| Subpipeline: if (!IsFullLTO && EnableUnrollAndJam && PTO.LoopUnrolling) |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)(LoopUnrollAndJamPass([Level](https://llvm.org/doxygen/namespacellvm_1_1PICLevel.html#a66ddbf1bb21f90ddc44260d1ca677b6b).getSpeedupLevel()))); |

| Subpipeline: if (!IsFullLTO)                                 |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(LoopUnrollPass(LoopUnrollOptions([Level](https://llvm.org/doxygen/namespacellvm_1_1PICLevel.html#a66ddbf1bb21f90ddc44260d1ca677b6b).getSpeedupLevel(), /*OnlyWhenForced=*/!PTO.LoopUnrolling,PTO.ForgetAllSCEVInLoopUnroll))); |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(WarnMissedTransformationsPass()); |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(SROAPass([SROAOptions::PreserveCFG](https://llvm.org/doxygen/namespacellvm.html#af4e437674a39417056e3028415053139a83b74c73aa3a3ef410382d9d1b4298a7))); |

- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(InferAlignmentPass());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(InstCombinePass());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)(LICMPass(PTO.LicmMssaOptCap, PTO.LicmMssaNoAccForPromotionCap,/*AllowSpeculation=*/true),/*UseMemorySSA=*/true));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(AlignmentFromAssumptionsPass());

**End of addVectorPasses Helper Function**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l01300](#1)

