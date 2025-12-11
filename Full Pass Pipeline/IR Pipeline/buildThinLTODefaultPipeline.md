# buildThinLTODefaultPipeline

**Thin sub-pipeline for link-time optimizations. [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/IRPassImages/buildThinLTODefaultPipeline.png?raw=true" />

### Details

| Subpipeline: if (!ImportSummary \|\| !ImportSummary->[withSupportsHotColdNew](https://llvm.org/doxygen/classllvm_1_1ModuleSummaryIndex.html#aaa0ec76907a0ec2d5ea618ca950568c4)()) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([MemProfRemoveInfo](https://llvm.org/doxygen/classllvm_1_1MemProfRemoveInfo.html)()); |

| Subpipeline: if (ImportSummary && [EnableMemProfContextDisambiguation](https://llvm.org/doxygen/namespacellvm.html#aa7e093749a47a0dd581e5b2bb37e53fa)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([MemProfContextDisambiguation](https://llvm.org/doxygen/classllvm_1_1MemProfContextDisambiguation.html)(ImportSummary, PGOOpt && PGOOpt->Action == [PGOOptions::SampleUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a9cbf1cb1b0731fc75926a6930592968a))); |

| Subpipeline: if (ImportSummary)                              |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([WholeProgramDevirtPass](https://llvm.org/doxygen/structllvm_1_1WholeProgramDevirtPass.html)(nullptr, ImportSummary)); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LowerTypeTestsPass](https://llvm.org/doxygen/classllvm_1_1LowerTypeTestsPass.html)(nullptr, ImportSummary)); |

| Subpipeline: if (Level == [OptimizationLevel::O0](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a6ca9e4f5478a77fa91fc56e1f1f6ba24)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LowerTypeTestsPass](https://llvm.org/doxygen/classllvm_1_1LowerTypeTestsPass.html)(nullptr, nullptr,[lowertypetests::DropTestKind::Assume](https://llvm.org/doxygen/namespacellvm_1_1lowertypetests.html#a28baf2df0f23eab12b60755416e83adaa4822c96fc1eebe031cde975d10a29e12))); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildCoroWrapper](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#a660b07e812aec4cfbfe78dd044a91807)([ThinOrFullLTOPhase::ThinLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a5c0973ae3fdda34daff394f30f81f19b))); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([EliminateAvailableExternallyPass](https://llvm.org/doxygen/classllvm_1_1EliminateAvailableExternallyPass.html)()); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GlobalDCEPass](https://llvm.org/doxygen/classllvm_1_1GlobalDCEPass.html)()); |
| **If Level == [OptimizationLevel::O0](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a6ca9e4f5478a77fa91fc56e1f1f6ba24), pipeline ends here.** |

| Subpipeline: if (\![UseCtxProfile](https://llvm.org/doxygen/namespacellvm.html#a35b0248358fffb691a8404695d9ee0c1).empty()) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildModuleInlinerPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#ab53586b47722fa95d93ae8b06f734742)(Level, [ThinOrFullLTOPhase::ThinLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a5c0973ae3fdda34daff394f30f81f19b))); |

| Subpipeline: if ([UseCtxProfile](https://llvm.org/doxygen/namespacellvm.html#a35b0248358fffb691a8404695d9ee0c1).empty()) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildModuleSimplificationPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#ad6f258d31ffa2d2e4dfaf990ba596d0d)(Level, [ThinOrFullLTOPhase::ThinLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a5c0973ae3fdda34daff394f30f81f19b))); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildModuleOptimizationPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#adf20f88f2a71fd5cd08708b9da72979a)(Level, [ThinOrFullLTOPhase::ThinLTOPostLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a5c0973ae3fdda34daff394f30f81f19b)));
- [addAnnotationRemarksPass](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#a38315765eaec2665ca76556b908a593d)(MPM);

**End of buildThinLTODefaultPipeline Sub-Pipeline**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l01814](#1)

