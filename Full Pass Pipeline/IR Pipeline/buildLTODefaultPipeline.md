# buildLTODefaultPipeline

**I believe this pipeline is unused in the current version of LLVM, as there are no references to it [[1]](#1)**.

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/IRPassImages/buildLTODefaultPipeline.png?raw=true" />

### Details

- [invokeFullLinkTimeOptimizationEarlyEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#ad3a19c4dfd315d77ffb14a769cf583af)(MPM, Level);

| Subpipeline: if (!ExportSummary \|\| !ExportSummary->[withSupportsHotColdNew](https://llvm.org/doxygen/classllvm_1_1ModuleSummaryIndex.html#aaa0ec76907a0ec2d5ea618ca950568c4)()) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([MemProfRemoveInfo](https://llvm.org/doxygen/classllvm_1_1MemProfRemoveInfo.html)()); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CrossDSOCFIPass](https://llvm.org/doxygen/classllvm_1_1CrossDSOCFIPass.html)());

| Subpipeline: if (Level == [OptimizationLevel::O0](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a6ca9e4f5478a77fa91fc56e1f1f6ba24)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([WholeProgramDevirtPass](https://llvm.org/doxygen/structllvm_1_1WholeProgramDevirtPass.html)(ExportSummary, nullptr)); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LowerTypeTestsPass](https://llvm.org/doxygen/classllvm_1_1LowerTypeTestsPass.html)(ExportSummary, nullptr)); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LowerTypeTestsPass](https://llvm.org/doxygen/classllvm_1_1LowerTypeTestsPass.html)(nullptr, nullptr,                   [lowertypetests::DropTestKind::Assume](https://llvm.org/doxygen/namespacellvm_1_1lowertypetests.html#a28baf2df0f23eab12b60755416e83adaa4822c96fc1eebe031cde975d10a29e12))); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildCoroWrapper](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#a660b07e812aec4cfbfe78dd044a91807)([ThinOrFullLTOPhase::FullLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a7757dfb07e9ac64f8c7076644e2deac1))); |
| [invokeFullLinkTimeOptimizationLastEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a079790ccc6b6d4fd34df68c5c500a46f)(MPM, Level); |
| [addAnnotationRemarksPass](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#a38315765eaec2665ca76556b908a593d)(MPM); |
| **If optimization level = O0, buildLTODefaultPipeline ends here.** |

| Subpipeline: if (PGOOpt && PGOOpt->Action == [PGOOptions::SampleUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a9cbf1cb1b0731fc75926a6930592968a)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SampleProfileLoaderPass](https://llvm.org/doxygen/classllvm_1_1SampleProfileLoaderPass.html)(PGOOpt->ProfileFile, PGOOpt->ProfileRemappingFile, [ThinOrFullLTOPhase::FullLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a7757dfb07e9ac64f8c7076644e2deac1))); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([RequireAnalysisPass<ProfileSummaryAnalysis, Module>](https://llvm.org/doxygen/structllvm_1_1RequireAnalysisPass.html)()); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([OpenMPOptPass](https://llvm.org/doxygen/classllvm_1_1OpenMPOptPass.html)([ThinOrFullLTOPhase::FullLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a7757dfb07e9ac64f8c7076644e2deac1)));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GlobalDCEPass](https://llvm.org/doxygen/classllvm_1_1GlobalDCEPass.html)(/*InLTOPostLink=*/true));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([InferFunctionAttrsPass](https://llvm.org/doxygen/structllvm_1_1InferFunctionAttrsPass.html)());

| **Subpipeline: if (Level.getSpeedupLevel() > 1)**            |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)([CallSiteSplittingPass](https://llvm.org/doxygen/structllvm_1_1CallSiteSplittingPass.html)(), PTO.EagerlyInvalidateAnalyses)); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PGOIndirectCallPromotion](https://llvm.org/doxygen/classllvm_1_1PGOIndirectCallPromotion.html)(true /* InLTO */, PGOOpt && PGOOpt->Action == [PGOOptions::SampleUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a9cbf1cb1b0731fc75926a6930592968a))); |
| CGPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PostOrderFunctionAttrsPass](https://llvm.org/doxygen/structllvm_1_1PostOrderFunctionAttrsPass.html)()); |
| CGPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ArgumentPromotionPass](https://llvm.org/doxygen/classllvm_1_1ArgumentPromotionPass.html)()); |
| CGPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createCGSCCToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a705c81498da25a438c1c2f8e802e6229)([SROAPass](https://llvm.org/doxygen/classllvm_1_1SROAPass.html)([SROAOptions::ModifyCFG](https://llvm.org/doxygen/namespacellvm.html#af4e437674a39417056e3028415053139acaaa9d6e801d3edf358e569e31d9f59c)))); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToPostOrderCGSCCPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6383dc1a150ac7cd92979a80681a71af)(std::move(CGPM))); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([IPSCCPPass](https://llvm.org/doxygen/classllvm_1_1IPSCCPPass.html)([IPSCCPOptions](https://llvm.org/doxygen/structllvm_1_1IPSCCPOptions.html)(/*AllowFuncSpec=*/ Level != [OptimizationLevel::Os](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a73679792a87ec44543a1cc09a5d8c3cc)  && Level != [OptimizationLevel::Oz](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a1e916712888d6a2d3952834c126460e7)))); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CalledValuePropagationPass](https://llvm.org/doxygen/classllvm_1_1CalledValuePropagationPass.html)()); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ReversePostOrderFunctionAttrsPass](https://llvm.org/doxygen/classllvm_1_1ReversePostOrderFunctionAttrsPass.html)());
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GlobalSplitPass](https://llvm.org/doxygen/classllvm_1_1GlobalSplitPass.html)());
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([WholeProgramDevirtPass](https://llvm.org/doxygen/structllvm_1_1WholeProgramDevirtPass.html)(ExportSummary, nullptr));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([NoRecurseLTOInferencePass](https://llvm.org/doxygen/classllvm_1_1NoRecurseLTOInferencePass.html)());

| Subpipeline: if (Level == [OptimizationLevel::O1](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#acfab17afad8d19eb90de02e684900ccd)) |
| :----------------------------------------------------------- |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LowerTypeTestsPass](https://llvm.org/doxygen/classllvm_1_1LowerTypeTestsPass.html)(ExportSummary, nullptr)); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LowerTypeTestsPass](https://llvm.org/doxygen/classllvm_1_1LowerTypeTestsPass.html)(nullptr, nullptr, [lowertypetests::DropTestKind::Assume](https://llvm.org/doxygen/namespacellvm_1_1lowertypetests.html#a28baf2df0f23eab12b60755416e83adaa4822c96fc1eebe031cde975d10a29e12))); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildCoroWrapper](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#a660b07e812aec4cfbfe78dd044a91807)([ThinOrFullLTOPhase::FullLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a7757dfb07e9ac64f8c7076644e2deac1))); |
| [invokeFullLinkTimeOptimizationLastEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a079790ccc6b6d4fd34df68c5c500a46f)(MPM, Level); |
| [addAnnotationRemarksPass](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#a38315765eaec2665ca76556b908a593d)(MPM); |
| **If optimization level = O1, buildLTODefaultPipeline ends here.** |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CoroEarlyPass](https://llvm.org/doxygen/structllvm_1_1CoroEarlyPass.html)());
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GlobalOptPass](https://llvm.org/doxygen/classllvm_1_1GlobalOptPass.html)());
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)([PromotePass](https://llvm.org/doxygen/classllvm_1_1PromotePass.html)()));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ConstantMergePass](https://llvm.org/doxygen/classllvm_1_1ConstantMergePass.html)());
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([DeadArgumentEliminationPass](https://llvm.org/doxygen/classllvm_1_1DeadArgumentEliminationPass.html)());
- PeepholeFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([InstCombinePass](https://llvm.org/doxygen/classllvm_1_1InstCombinePass.html)());

| Subpipeline: if (Level.getSpeedupLevel() > 1)                |
| ------------------------------------------------------------ |
| PeepholeFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([AggressiveInstCombinePass](https://llvm.org/doxygen/classllvm_1_1AggressiveInstCombinePass.html)()); |

- [invokePeepholeEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a992749181a4f666d5192eda4300b70cc)(PeepholeFPM, Level);
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)(std::move(PeepholeFPM),PTO.EagerlyInvalidateAnalyses));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ExpandVariadicsPass](https://llvm.org/doxygen/classllvm_1_1ExpandVariadicsPass.html)([ExpandVariadicsMode::Optimize](https://llvm.org/doxygen/namespacellvm.html#a4981871ea1a597d1b8aa1a8ac9326e76a8346db516e5f3aa534827e7d6c166744)));

| Subpipeline: if (EnableModuleInliner)                        |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ModuleInlinerPass](https://llvm.org/doxygen/classllvm_1_1ModuleInlinerPass.html)([getInlineParamsFromOptLevel](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#a47144f1542bc8c796ab5f24db367b532)(Level),[UseInlineAdvisor](https://llvm.org/doxygen/namespacellvm.html#a48b65c922f69d3d7f0ed90167cbeca8d),[ThinOrFullLTOPhase::FullLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a7757dfb07e9ac64f8c7076644e2deac1))); |

| Subpipeline: if (!EnableModuleInliner)                       |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ModuleInlinerWrapperPass](https://llvm.org/doxygen/classllvm_1_1ModuleInlinerWrapperPass.html)([getInlineParamsFromOptLevel](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#a47144f1542bc8c796ab5f24db367b532)(Level),/* MandatoryFirst */ true, [InlineContext](https://llvm.org/doxygen/structllvm_1_1InlineContext.html){[ThinOrFullLTOPhase::FullLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a7757dfb07e9ac64f8c7076644e2deac1), [InlinePass::CGSCCInliner](https://llvm.org/doxygen/namespacellvm.html#a051cd0cc5f9d159ee0960b13051e5939a183b8bf4eb650f78f82c0aad756b6d96)})); |

| Subpipeline: if ([EnableMemProfContextDisambiguation](https://llvm.org/doxygen/namespacellvm.html#aa7e093749a47a0dd581e5b2bb37e53fa)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([MemProfContextDisambiguation](https://llvm.org/doxygen/classllvm_1_1MemProfContextDisambiguation.html)(/*Summary=*/nullptr, PGOOpt && PGOOpt->Action == [PGOOptions::SampleUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a9cbf1cb1b0731fc75926a6930592968a))); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GlobalOptPass](https://llvm.org/doxygen/classllvm_1_1GlobalOptPass.html)());
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([OpenMPOptPass](https://llvm.org/doxygen/classllvm_1_1OpenMPOptPass.html)([ThinOrFullLTOPhase::FullLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a7757dfb07e9ac64f8c7076644e2deac1)));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GlobalDCEPass](https://llvm.org/doxygen/classllvm_1_1GlobalDCEPass.html)(/*InLTOPostLink=*/true));
- CGPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ArgumentPromotionPass](https://llvm.org/doxygen/classllvm_1_1ArgumentPromotionPass.html)());
- CGPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CoroSplitPass](https://llvm.org/doxygen/structllvm_1_1CoroSplitPass.html)(Level !=[OptimizationLevel::O0](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a6ca9e4f5478a77fa91fc56e1f1f6ba24)));
- CGPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CoroAnnotationElidePass](https://llvm.org/doxygen/structllvm_1_1CoroAnnotationElidePass.html)());
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToPostOrderCGSCCPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6383dc1a150ac7cd92979a80681a71af)(std::move(CGPM)));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([InstCombinePass](https://llvm.org/doxygen/classllvm_1_1InstCombinePass.html)());
- [invokePeepholeEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a992749181a4f666d5192eda4300b70cc)(FPM, Level);

| Subpipeline: if ([EnableConstraintElimination](https://llvm.org/doxygen/namespacellvm.html#a6319337be6e7b580d003a200c11d9ab6)) |
| ------------------------------------------------------------ |
| FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([ConstraintEliminationPass](https://llvm.org/doxygen/classllvm_1_1ConstraintEliminationPass.html)()); |

- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([JumpThreadingPass](https://llvm.org/doxygen/classllvm_1_1JumpThreadingPass.html)());

| Subpipeline: if (PGOOpt && PGOOpt->CSAction == [PGOOptions::CSIRInstr](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#acf3f319824303e495d7326e35538b250ad626f6abde9ca8fb0a8e97125114f11c)) |
| ------------------------------------------------------------ |
| addPGOInstrPasses(MPM, Level, /*RunProfileGen=*/true, /*IsCS=*/true, PGOOpt->AtomicCounterUpdate, PGOOpt->CSProfileGenFile, PGOOpt->ProfileRemappingFile); |

| Subpipeline: if (PGOOpt->CSAction == [PGOOptions::CSIRUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#acf3f319824303e495d7326e35538b250a0003b9f9d3be4b2a2bef9c7ceec1d77b)) |
| ------------------------------------------------------------ |
| addPGOInstrPasses(MPM, Level, /*RunProfileGen=*/false, /*IsCS=*/true, PGOOpt->AtomicCounterUpdate, PGOOpt->ProfileFile, PGOOpt->ProfileRemappingFile); |

- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SROAPass](https://llvm.org/doxygen/classllvm_1_1SROAPass.html)([SROAOptions::ModifyCFG](https://llvm.org/doxygen/namespacellvm.html#af4e437674a39417056e3028415053139acaaa9d6e801d3edf358e569e31d9f59c)));

- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([TailCallElimPass](https://llvm.org/doxygen/classllvm_1_1TailCallElimPass.html)(/*UpdateFunctionEntryCount=*/isInstrumentedPGOUse()));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)(std::move(FPM), PTO.EagerlyInvalidateAnalyses));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToPostOrderCGSCCPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6383dc1a150ac7cd92979a80681a71af)([PostOrderFunctionAttrsPass](https://llvm.org/doxygen/structllvm_1_1PostOrderFunctionAttrsPass.html)()));

| Subpipeline: if ([EnableGlobalAnalyses](https://llvm.org/doxygen/namespacellvm.html#a85baa9f8b9d7e23d9eb749c8f8202925)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([RequireAnalysisPass](https://llvm.org/doxygen/structllvm_1_1RequireAnalysisPass.html)()); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)([InvalidateAnalysisPass](https://llvm.org/doxygen/structllvm_1_1InvalidateAnalysisPass.html)())); |

- MainFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)([LICMPass](https://llvm.org/doxygen/classllvm_1_1LICMPass.html)(PTO.LicmMssaOptCap, PTO.LicmMssaNoAccForPromotionCap, /*AllowSpeculation=*/true), /*USeMemorySSA=*/true));

| Subpipeline: if ([RunNewGVN](https://llvm.org/doxygen/namespacellvm.html#a02d5919dbfcf1efa505224c36ae070e9)) |
| ------------------------------------------------------------ |
| MainFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([NewGVNPass](https://llvm.org/doxygen/classllvm_1_1NewGVNPass.html)()); |

| Subpipeline: if (! [RunNewGVN](https://llvm.org/doxygen/namespacellvm.html#a02d5919dbfcf1efa505224c36ae070e9)) |
| ------------------------------------------------------------ |
| MainFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GVNPass](https://llvm.org/doxygen/classllvm_1_1GVNPass.html)()); |

- MainFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([MemCpyOptPass](https://llvm.org/doxygen/classllvm_1_1MemCpyOptPass.html)());
- MainFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([DSEPass](https://llvm.org/doxygen/classllvm_1_1DSEPass.html)());
- MainFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([MoveAutoInitPass](https://llvm.org/doxygen/classllvm_1_1MoveAutoInitPass.html)());
- MainFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([MergedLoadStoreMotionPass](https://llvm.org/doxygen/classllvm_1_1MergedLoadStoreMotionPass.html)());
- [invokeVectorizerStartEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a1bd4ee77dc2e2e93591e982a816ffe44)(MainFPM, Level);

| Subpipeline: if ([EnableLoopFlatten](https://llvm.org/doxygen/namespacellvm.html#a433d106c0cf55213721faf7a87c9aff8) && Level.getSpeedupLevel() > 1) |
| ------------------------------------------------------------ |
| LPM.addPass([LoopFlattenPass](https://llvm.org/doxygen/classllvm_1_1LoopFlattenPass.html)()); |

- LPM.addPass([IndVarSimplifyPass](https://llvm.org/doxygen/classllvm_1_1IndVarSimplifyPass.html)());
- LPM.addPass([LoopDeletionPass](https://llvm.org/doxygen/classllvm_1_1LoopDeletionPass.html)());
- LPM.addPass([LoopFullUnrollPass](https://llvm.org/doxygen/classllvm_1_1LoopFullUnrollPass.html)(Level.getSpeedupLevel(), /* OnlyWhenForced= */ !PTO.LoopUnrolling, PTO.ForgetAllSCEVInLoopUnroll));
- MainFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)(std::move(LPM), /*UseMemorySSA=*/false));
- MainFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LoopDistributePass](https://llvm.org/doxygen/classllvm_1_1LoopDistributePass.html)());
- addVectorPasses(Level, MainFPM, /* IsFullLTO */ true);
- [invokeVectorizerEndEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a875ab96deb3d2924beb8d92734de7fc6)(MainFPM, Level);
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToPostOrderCGSCCPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6383dc1a150ac7cd92979a80681a71af)([OpenMPOptCGSCCPass](https://llvm.org/doxygen/classllvm_1_1OpenMPOptCGSCCPass.html)([ThinOrFullLTOPhase::FullLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a7757dfb07e9ac64f8c7076644e2deac1))));
- [invokePeepholeEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a992749181a4f666d5192eda4300b70cc)(MainFPM, Level);
- MainFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([JumpThreadingPass](https://llvm.org/doxygen/classllvm_1_1JumpThreadingPass.html)());
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)(std::move(MainFPM), PTO.EagerlyInvalidateAnalyses));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LowerTypeTestsPass](https://llvm.org/doxygen/classllvm_1_1LowerTypeTestsPass.html)(ExportSummary, nullptr));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LowerTypeTestsPass](https://llvm.org/doxygen/classllvm_1_1LowerTypeTestsPass.html)(nullptr, nullptr, [lowertypetests::DropTestKind::Assume](https://llvm.org/doxygen/namespacellvm_1_1lowertypetests.html#a28baf2df0f23eab12b60755416e83adaa4822c96fc1eebe031cde975d10a29e12)));

| Subpipeline: if ([EnableHotColdSplit](https://llvm.org/doxygen/namespacellvm.html#aa609be5918d238947e1786bfd4d51ae8)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([HotColdSplittingPass](https://llvm.org/doxygen/classllvm_1_1HotColdSplittingPass.html)()); |

- LateFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LoopSinkPass](https://llvm.org/doxygen/classllvm_1_1LoopSinkPass.html)());
- LateFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([DivRemPairsPass](https://llvm.org/doxygen/structllvm_1_1DivRemPairsPass.html)());
- LateFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SimplifyCFGPass](https://llvm.org/doxygen/classllvm_1_1SimplifyCFGPass.html)([SimplifyCFGOptions](https://llvm.org/doxygen/structllvm_1_1SimplifyCFGOptions.html)().convertSwitchRangeToICmp(true).convertSwitchToArithmetic(true).hoistCommonInsts(true).speculateUnpredictables(true)));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)(std::move(LateFPM)));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([EliminateAvailableExternallyPass](https://llvm.org/doxygen/classllvm_1_1EliminateAvailableExternallyPass.html)());
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GlobalDCEPass](https://llvm.org/doxygen/classllvm_1_1GlobalDCEPass.html)(/*InLTOPostLink=*/true));

| Subpipeline: if (PTO.MergeFunctions)                         |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([MergeFunctionsPass](https://llvm.org/doxygen/classllvm_1_1MergeFunctionsPass.html)()); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([RelLookupTableConverterPass](https://llvm.org/doxygen/classllvm_1_1RelLookupTableConverterPass.html)());

| Subpipeline: if (PTO.CallGraphProfile)                       |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CGProfilePass](https://llvm.org/doxygen/classllvm_1_1CGProfilePass.html)(/*InLTOPostLink=*/true)); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CoroCleanupPass](https://llvm.org/doxygen/structllvm_1_1CoroCleanupPass.html)());
- [invokeFullLinkTimeOptimizationLastEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a079790ccc6b6d4fd34df68c5c500a46f)(MPM, Level);
- [addAnnotationRemarksPass](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#a38315765eaec2665ca76556b908a593d)(MPM);

**End of BuildLTODefaultPipeline**

## References

[1] [https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#ab319565ffed9e4cb2aff1aa78847ec2d](#1)







