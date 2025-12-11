# buildModuleSimplificationPipeline

**Builds the LLVM module simplification and canonicalization sub-pipeline included in the default module optimization pipelines (including O1, O2, O3, but not O0 due to being specific to optimization). It does not destroy semantic information, and may be repeatedly run on a module without consequence. This pipeline does perform some simplifications that may be permanent [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/IRPassImages/buildModuleSimplificationPipeline.png?raw=true" />


### Details

| Subpipeline: if (PGOOpt && PGOOpt->PseudoProbeForProfiling && [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950) != [ThinOrFullLTOPhase::ThinLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a5c0973ae3fdda34daff394f30f81f19b)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SampleProfileProbePass](https://llvm.org/doxygen/classllvm_1_1SampleProfileProbePass.html)(TM)); |

| Subpipeline: if ([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950) == [ThinOrFullLTOPhase::ThinLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a5c0973ae3fdda34daff394f30f81f19b) && !LoadSampleProfile) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PGOIndirectCallPromotion](https://llvm.org/doxygen/classllvm_1_1PGOIndirectCallPromotion.html)(true /* InLTO */, HasSampleProfile)); |

| Subpipeline: if ([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950) != [ThinOrFullLTOPhase::ThinLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a5c0973ae3fdda34daff394f30f81f19b)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PGOIndirectCallPromotion](https://llvm.org/doxygen/classllvm_1_1PGOIndirectCallPromotion.html)(true /* InLTO */, HasSampleProfile)); |

| Subpipeline: if ([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950) != [ThinOrFullLTOPhase::ThinLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a5c0973ae3fdda34daff394f30f81f19b)) && (Level == [OptimizationLevel::O3](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a097296a5feaefc188dafa71b19204714)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([InferFunctionAttrsPass](https://llvm.org/doxygen/structllvm_1_1InferFunctionAttrsPass.html)()); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CoroEarlyPass](https://llvm.org/doxygen/structllvm_1_1CoroEarlyPass.html)()); |
| EarlyFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([EntryExitInstrumenterPass](https://llvm.org/doxygen/structllvm_1_1EntryExitInstrumenterPass.html)(/*PostInlining=*/false)); |
| EarlyFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LowerExpectIntrinsicPass](https://llvm.org/doxygen/structllvm_1_1LowerExpectIntrinsicPass.html)()); |
| EarlyFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SimplifyCFGPass](https://llvm.org/doxygen/classllvm_1_1SimplifyCFGPass.html)()); |
| EarlyFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SROAPass](https://llvm.org/doxygen/classllvm_1_1SROAPass.html)([SROAOptions::ModifyCFG](https://llvm.org/doxygen/namespacellvm.html#af4e437674a39417056e3028415053139acaaa9d6e801d3edf358e569e31d9f59c))); |
| EarlyFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([EarlyCSEPass](https://llvm.org/doxygen/structllvm_1_1EarlyCSEPass.html)()); |
| EarlyFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CallSiteSplittingPass](https://llvm.org/doxygen/structllvm_1_1CallSiteSplittingPass.html)()); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)(std::move(EarlyFPM), PTO.EagerlyInvalidateAnalyses)); |

| Subpipeline: if ([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950) != [ThinOrFullLTOPhase::ThinLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a5c0973ae3fdda34daff394f30f81f19b)) && (Level != [OptimizationLevel::O3](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a097296a5feaefc188dafa71b19204714)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([InferFunctionAttrsPass](https://llvm.org/doxygen/structllvm_1_1InferFunctionAttrsPass.html)()); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CoroEarlyPass](https://llvm.org/doxygen/structllvm_1_1CoroEarlyPass.html)()); |
| EarlyFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([EntryExitInstrumenterPass](https://llvm.org/doxygen/structllvm_1_1EntryExitInstrumenterPass.html)(/*PostInlining=*/false)); |
| EarlyFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LowerExpectIntrinsicPass](https://llvm.org/doxygen/structllvm_1_1LowerExpectIntrinsicPass.html)()); |
| EarlyFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SimplifyCFGPass](https://llvm.org/doxygen/classllvm_1_1SimplifyCFGPass.html)()); |
| EarlyFPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SROAPass](https://llvm.org/doxygen/classllvm_1_1SROAPass.html)([SROAOptions::ModifyCFG](https://llvm.org/doxygen/namespacellvm.html#af4e437674a39417056e3028415053139acaaa9d6e801d3edf358e569e31d9f59c))); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)(std::move(EarlyFPM), PTO.EagerlyInvalidateAnalyses)); |

| Subpipeline: if (LoadSampleProfile)                          |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SampleProfileLoaderPass](https://llvm.org/doxygen/classllvm_1_1SampleProfileLoaderPass.html)(PGOOpt->ProfileFile, PGOOpt->ProfileRemappingFile, [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950), FS)); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([RequireAnalysisPass](https://llvm.org/doxygen/structllvm_1_1RequireAnalysisPass.html)()); |

| Subpipeline: if (LoadSampleProfile) && (! [isLTOPreLink](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#acaebc8d799e882b2896fcee54e070388)([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950))) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PGOIndirectCallPromotion](https://llvm.org/doxygen/classllvm_1_1PGOIndirectCallPromotion.html)(true /* IsInLTO */, true /* SamplePGO */)); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([OpenMPOptPass](https://llvm.org/doxygen/classllvm_1_1OpenMPOptPass.html)([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950)));

| Subpipeline: if ([AttributorRun](https://llvm.org/doxygen/namespacellvm.html#ae8aa4face98a935359ed33c992c4269e) & [AttributorRunOption::MODULE](https://llvm.org/doxygen/namespacellvm.html#a51e547c2283920aa77da2650a8ee3a7aa6b7748115db77a5a98a54363b6c74203)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([AttributorPass](https://llvm.org/doxygen/structllvm_1_1AttributorPass.html)()); |

| Subpipeline: if ([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950) == [ThinOrFullLTOPhase::ThinLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a5c0973ae3fdda34daff394f30f81f19b)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LowerTypeTestsPass](https://llvm.org/doxygen/classllvm_1_1LowerTypeTestsPass.html)(nullptr, nullptr, [lowertypetests::DropTestKind::Assume](https://llvm.org/doxygen/namespacellvm_1_1lowertypetests.html#a28baf2df0f23eab12b60755416e83adaa4822c96fc1eebe031cde975d10a29e12))); |

- [invokePipelineEarlySimplificationEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a9a94759ace31aca9af485567995189ba)(MPM, Level, [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([IPSCCPPass](https://llvm.org/doxygen/classllvm_1_1IPSCCPPass.html)([IPSCCPOptions](https://llvm.org/doxygen/structllvm_1_1IPSCCPOptions.html)(/*AllowFuncSpec=*/Level != [OptimizationLevel::Os](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a73679792a87ec44543a1cc09a5d8c3cc) && Level != [OptimizationLevel::Oz](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a1e916712888d6a2d3952834c126460e7) && ! [isLTOPreLink](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#acaebc8d799e882b2896fcee54e070388)([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950)))));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CalledValuePropagationPass](https://llvm.org/doxygen/classllvm_1_1CalledValuePropagationPass.html)());
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GlobalOptPass](https://llvm.org/doxygen/classllvm_1_1GlobalOptPass.html)());
- GlobalCleanupPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PromotePass](https://llvm.org/doxygen/classllvm_1_1PromotePass.html)());
- GlobalCleanupPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([InstCombinePass](https://llvm.org/doxygen/classllvm_1_1InstCombinePass.html)());
- [invokePeepholeEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a992749181a4f666d5192eda4300b70cc)(GlobalCleanupPM, Level);
- GlobalCleanupPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SimplifyCFGPass](https://llvm.org/doxygen/classllvm_1_1SimplifyCFGPass.html)([SimplifyCFGOptions](https://llvm.org/doxygen/structllvm_1_1SimplifyCFGOptions.html)().convertSwitchRangeToICmp(true)));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)(std::move(GlobalCleanupPM), PTO.EagerlyInvalidateAnalyses));

| Subpipeline: if (IsPGOInstrGen \|\| IsPGOInstrUse \|\| IsMemprofUse \|\| IsCtxProfGen \|\| IsCtxProfUse \|\| IsColdFuncOnlyInstrGen) |
| ------------------------------------------------------------ |
| addPreInlinerPasses(MPM, Level, [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950)); |

| Subpipeline: if (IsPGOInstrGen \|\| IsPGOInstrUse)           |
| ------------------------------------------------------------ |
| addPGOInstrPasses(MPM, Level, /*RunProfileGen=*/IsPGOInstrGen, /*IsCS=*/false, PGOOpt->AtomicCounterUpdate, PGOOpt->ProfileFile, PGOOpt->ProfileRemappingFile); |

| Subpipeline: if !(IsPGOInstrGen \|\| IsPGOInstrUse) &&  (IsCtxProfGen && IsCtxProfUse) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PGOInstrumentationGen](https://llvm.org/doxygen/classllvm_1_1PGOInstrumentationGen.html)([PGOInstrumentationType::CTXPROF](https://llvm.org/doxygen/namespacellvm.html#a405905ea235b6f5793566aa1411d2b85a5f4727eb0c55bc39f1f9a91a3f802d0c))); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([AssignGUIDPass](https://llvm.org/doxygen/classllvm_1_1AssignGUIDPass.html)()); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PGOCtxProfFlatteningPass](https://llvm.org/doxygen/classllvm_1_1PGOCtxProfFlatteningPass.html)(/*IsPreThinlink=*/true)); |

| Subpipeline: if !(IsPGOInstrGen \|\| IsPGOInstrUse) &&  (IsCtxProfGen) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PGOInstrumentationGen](https://llvm.org/doxygen/classllvm_1_1PGOInstrumentationGen.html)([PGOInstrumentationType::CTXPROF](https://llvm.org/doxygen/namespacellvm.html#a405905ea235b6f5793566aa1411d2b85a5f4727eb0c55bc39f1f9a91a3f802d0c))); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([AssignGUIDPass](https://llvm.org/doxygen/classllvm_1_1AssignGUIDPass.html)()); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([NoinlineNonPrevailing](https://llvm.org/doxygen/classllvm_1_1NoinlineNonPrevailing.html)()); |
| addPostPGOLoopRotation(MPM, Level);                          |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PGOCtxProfLoweringPass](https://llvm.org/doxygen/classllvm_1_1PGOCtxProfLoweringPass.html)()); |

| Subpipeline: if !(IsPGOInstrGen \|\| IsPGOInstrUse) &&  !(IsCtxProfGen \|\| IsCtxProfUse) && (IsColdFuncOnlyInstrGen) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PGOInstrumentationGen](https://llvm.org/doxygen/classllvm_1_1PGOInstrumentationGen.html)([PGOInstrumentationType::CTXPROF](https://llvm.org/doxygen/namespacellvm.html#a405905ea235b6f5793566aa1411d2b85a5f4727eb0c55bc39f1f9a91a3f802d0c))); |
| addPGOInstrPasses(MPM, Level, /* RunProfileGen */ true, /* IsCS */ false,/* AtomicCounterUpdate */ false,[InstrumentColdFuncOnlyPath](https://llvm.org/doxygen/namespacellvm.html#a851821c4d7aa94b0141286a13d74e956),/* ProfileRemappingFile */ ""); |

| Subpipeline: if (IsPGOInstrGen \|\| IsPGOInstrUse \|\| IsCtxProfGen) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PGOIndirectCallPromotion](https://llvm.org/doxygen/classllvm_1_1PGOIndirectCallPromotion.html)(false, false)); |

| Subpipeline: if (IsPGOPreLink && PGOOpt->CSAction == [PGOOptions::CSIRInstr](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#acf3f319824303e495d7326e35538b250ad626f6abde9ca8fb0a8e97125114f11c)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PGOInstrumentationGenCreateVar](https://llvm.org/doxygen/classllvm_1_1PGOInstrumentationGenCreateVar.html)(PGOOpt->CSProfileGenFile, [EnableSampledInstr](https://llvm.org/doxygen/namespacellvm.html#a410c31ccbe21e6dab8312dc00c671cbf))); |

| Subpipeline: if (IsMemprofUse)                               |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([MemProfUsePass](https://llvm.org/doxygen/classllvm_1_1MemProfUsePass.html)(PGOOpt->MemoryProfile, FS)); |

| Subpipeline: if (PGOOpt && (PGOOpt->Action == [PGOOptions::IRUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a0c03d67d2ee41484066dade662f2fca5) \|\| PGOOpt->Action == [PGOOptions::SampleUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a9cbf1cb1b0731fc75926a6930592968a))) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([PGOForceFunctionAttrsPass](https://llvm.org/doxygen/structllvm_1_1PGOForceFunctionAttrsPass.html)(PGOOpt->ColdOptType)); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([AlwaysInlinerPass](https://llvm.org/doxygen/classllvm_1_1AlwaysInlinerPass.html)(/*InsertLifetimeIntrinsics=*/true));

| Subpipeline: if ([EnableModuleInliner](https://llvm.org/doxygen/namespacellvm.html#a16f10910756f29cd705b61baaddbcb52)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildModuleInlinerPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#ab53586b47722fa95d93ae8b06f734742)(Level, [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950))); |

| Subpipeline: if (! [EnableModuleInliner](https://llvm.org/doxygen/namespacellvm.html#a16f10910756f29cd705b61baaddbcb52)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildInlinerPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a08240a2eba496a292cec022c5093f621)(Level, [Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950))); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([DeadArgumentEliminationPass](https://llvm.org/doxygen/classllvm_1_1DeadArgumentEliminationPass.html)());

| Subpipeline: if ([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950) == [ThinOrFullLTOPhase::ThinLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a5c0973ae3fdda34daff394f30f81f19b)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([SimplifyTypeTestsPass](https://llvm.org/doxygen/classllvm_1_1SimplifyTypeTestsPass.html)()); |

| Subpipeline: if ([Phase](https://llvm.org/doxygen/AArch64FalkorHWPFFix_8cpp.html#a780618ccf661aebc12f8d991d294c950) != [ThinOrFullLTOPhase::ThinLTOPreLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49ad94cc56b0a9155d607f2609b0f5c39d3)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CoroCleanupPass](https://llvm.org/doxygen/structllvm_1_1CoroCleanupPass.html)()); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GlobalOptPass](https://llvm.org/doxygen/classllvm_1_1GlobalOptPass.html)());
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GlobalDCEPass](https://llvm.org/doxygen/classllvm_1_1GlobalDCEPass.html)());

**End of buildModuleSimplificationPipeline**

## References

[1] [https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#ad6f258d31ffa2d2e4dfaf990ba596d0d](#1)









