# buildO0DefaultPipeline

**Sub-pipeline to build default pipeline for O0. This is the no optimization pipeline, so many of the passes are invoking callbacks that may have been added. [[1]](#1).**


### Overview

<img width="1724" height="2150" alt="graphviz-12" src="https://github.com/user-attachments/assets/c60e98e2-a5db-4ad8-9214-d8622aa04345" />


### Details

| Subpipeline: if (PGOOpt && PGOOpt->PseudoProbeForProfiling)  |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SampleProfileProbePass](https://llvm.org/doxygen/classllvm_1_1SampleProfileProbePass.html)(TM)); |

| Subpipeline: if (PGOOpt && (PGOOpt->Action == [PGOOptions::IRInstr](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a0ee4f7584b41e663a274753a6e9a9c34) \|\| PGOOpt->Action == [PGOOptions::IRUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a0c03d67d2ee41484066dade662f2fca5))) |
| ------------------------------------------------------------ |
| [addPGOInstrPassesForO0](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a29e2daa91f972fe84e88135d0f6967cf)(MPM,/*RunProfileGen=*/(PGOOpt->Action == [PGOOptions::IRInstr](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a0ee4f7584b41e663a274753a6e9a9c34)),/*IsCS=*/false, PGOOpt->AtomicCounterUpdate, PGOOpt->ProfileFile,PGOOpt->ProfileRemappingFile); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)([EntryExitInstrumenterPass](https://llvm.org/doxygen/structllvm_1_1EntryExitInstrumenterPass.html)(/*PostInlining=*/false)));
- [invokePipelineStartEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a7be5d1c757e25b6be1bd5634f159ceab)(MPM, Level);

| Subpipeline: if (PGOOpt && PGOOpt->DebugInfoForProfiling)    |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)([AddDiscriminatorsPass](https://llvm.org/doxygen/classllvm_1_1AddDiscriminatorsPass.html)())); |

| Subpipeline: if (PGOOpt && PGOOpt->Action == [PGOOptions::SampleUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a9cbf1cb1b0731fc75926a6930592968a)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SampleProfileLoaderPass](https://llvm.org/doxygen/classllvm_1_1SampleProfileLoaderPass.html)(PGOOpt->ProfileFile,PGOOpt->ProfileRemappingFile,[ThinOrFullLTOPhase::None](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a6adf97f83acf6453d4a6a4b1070f3754), nullptr,/*DisableSampleProfileInlining=*/true,/*UseFlattenedProfile=*/true)); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([RequireAnalysisPass<ProfileSummaryAnalysis, Module\>](https://llvm.org/doxygen/structllvm_1_1RequireAnalysisPass.html)()); |

- [invokePipelineEarlySimplificationEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a9a94759ace31aca9af485567995189ba)(MPM, Level, [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([AlwaysInlinerPass](https://llvm.org/doxygen/classllvm_1_1AlwaysInlinerPass.html)(/*InsertLifetimeIntrinsics=*/false));

| Subpipeline: if (PTO.MergeFunctions)                         |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([MergeFunctionsPass](https://llvm.org/doxygen/classllvm_1_1MergeFunctionsPass.html)()); |

| Subpipeline: if ([EnableMatrix](https://llvm.org/doxygen/namespacellvm.html#a1b884b5edce9e0b55d4a1fe319d54244)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)([LowerMatrixIntrinsicsPass](https://llvm.org/doxygen/classllvm_1_1LowerMatrixIntrinsicsPass.html)(true))); |

| Subpipeline: if (!CGSCCOptimizerLateEPCallbacks.empty())     |
| ------------------------------------------------------------ |
| [invokeCGSCCOptimizerLateEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a24bbb807c0f1667d9dca483258747a59)(CGPM, Level); |

| Subpipeline: if (!CGSCCOptimizerLateEPCallbacks.empty() && !CGPM.[isEmpty](https://llvm.org/doxygen/classllvm_1_1PassManager.html#afdd422a60efda415b943a1c35dcd7de2)()) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToPostOrderCGSCCPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6383dc1a150ac7cd92979a80681a71af)(std::move(CGPM))); |

| Subpipeline: if (!LateLoopOptimizationsEPCallbacks.empty())  |
| ------------------------------------------------------------ |
| [invokeLateLoopOptimizationsEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#ac2b1153446499aae16b90ea6bda946e4)(LPM, Level); |

| Subpipeline: if (!LateLoopOptimizationsEPCallbacks.empty() && !LPM.isEmpty()) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)(std::move(LPM)))); |

| Subpipeline: if (!LoopOptimizerEndEPCallbacks.empty())       |
| ------------------------------------------------------------ |
| [invokeLoopOptimizerEndEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#aa30bda56b0554c3925dba6626fd9fff6)(LPM, Level); |

| Subpipeline: if (!LoopOptimizerEndEPCallbacks.empty() && !LPM.isEmpty()) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)(std::move(LPM)))); |

| Subpipeline: if (!ScalarOptimizerLateEPCallbacks.empty())    |
| ------------------------------------------------------------ |
| [invokeScalarOptimizerLateEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a2e0e9b1cc99f7bbf615c9a7513938a0c)(FPM, Level); |

| Subpipeline: if (!ScalarOptimizerLateEPCallbacks.empty() && !FPM.[isEmpty](https://llvm.org/doxygen/classllvm_1_1PassManager.html#afdd422a60efda415b943a1c35dcd7de2)()) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)(std::move(FPM))); |

- [invokeOptimizerEarlyEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a17a17ea5b5ceb7624eec6f9dd79f36a4)(MPM, Level, [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950));

| Subpipeline: if (!VectorizerStartEPCallbacks.empty())        |
| ------------------------------------------------------------ |
| [invokeVectorizerStartEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a1bd4ee77dc2e2e93591e982a816ffe44)(FPM, Level); |

| Subpipeline: if (!VectorizerStartEPCallbacks.empty() && !FPM.[isEmpty](https://llvm.org/doxygen/classllvm_1_1PassManager.html#afdd422a60efda415b943a1c35dcd7de2)()) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)(std::move(FPM))); |

| Subpipeline: if (!VectorizerEndEPCallbacks.empty())          |
| ------------------------------------------------------------ |
| [invokeVectorizerEndEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a875ab96deb3d2924beb8d92734de7fc6)(FPM, Level); |

| Subpipeline: if (!VectorizerEndEPCallbacks.empty() && !FPM.[isEmpty](https://llvm.org/doxygen/classllvm_1_1PassManager.html#afdd422a60efda415b943a1c35dcd7de2)()) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)(std::move(FPM))); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildCoroWrapper](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#a660b07e812aec4cfbfe78dd044a91807)([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950)));

| Subpipeline: if (\![isLTOPreLink](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#acaebc8d799e882b2896fcee54e070388)([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950))) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([AllocTokenPass](https://llvm.org/doxygen/classllvm_1_1AllocTokenPass.html)()); |

- [invokeOptimizerLastEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#af2f3b63161e415605292b1cc40b08ac1)(MPM, Level, [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950));

| Subpipeline: if ([isLTOPreLink](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#acaebc8d799e882b2896fcee54e070388)([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950))) |
| ------------------------------------------------------------ |
| addRequiredLTOPreLinkPasses(MPM);                            |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)([AnnotationRemarksPass](https://llvm.org/doxygen/structllvm_1_1AnnotationRemarksPass.html)()));

**End of buildO0DefaultPipeline Sub-Pipeline**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l02247](#1)

