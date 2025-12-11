# buildFatLTODefaultPipeline

**Build the fat link-time optimization pipeline. [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/IRPassImages/buildFatLTODefaultPipeline.png?raw=true" />

### Details

| Subpipeline: if (ThinLTO)                                    |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildThinLTOPreLinkDefaultPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a2832cb00a6c94208b4a06696eeeabf99)(Level)); |

| Subpipeline: if (!ThinLTO)                                   |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildLTOPreLinkDefaultPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#af7de51d7cbb98b83f2c01faf23b72472)(Level)); |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([EmbedBitcodePass](https://llvm.org/doxygen/classllvm_1_1EmbedBitcodePass.html)(ThinLTO, EmitSummary));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([FatLtoCleanup](https://llvm.org/doxygen/classllvm_1_1FatLtoCleanup.html)());
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([LowerTypeTestsPass](https://llvm.org/doxygen/classllvm_1_1LowerTypeTestsPass.html)(nullptr, nullptr, [lowertypetests::DropTestKind::All](https://llvm.org/doxygen/namespacellvm_1_1lowertypetests.html#a28baf2df0f23eab12b60755416e83adaab1c94ca2fbc3e78fc30069c8d0f01680)));

| Subpipeline: if (ThinLTO && PGOOpt && PGOOpt->Action == [PGOOptions::SampleUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a9cbf1cb1b0731fc75926a6930592968a)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildThinLTODefaultPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#ab7d260f2f928c81a2d225f2d1aafad0e)(Level, /*ImportSummary=*/nullptr)); |

| Subpipeline: if (!ThinLTO \|\| !PGOOpt \|\| PGOOpt->Action != [PGOOptions::SampleUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a9cbf1cb1b0731fc75926a6930592968a)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildModuleOptimizationPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#adf20f88f2a71fd5cd08708b9da72979a)(Level, [ThinOrFullLTOPhase::None](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a6adf97f83acf6453d4a6a4b1070f3754))); |
| [addAnnotationRemarksPass](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#a38315765eaec2665ca76556b908a593d)(MPM); |

| Subpipeline: if (ThinLTO && (!PGOOpt \|\| PGOOpt->Action != [PGOOptions::SampleUse](https://llvm.org/doxygen/structllvm_1_1PGOOptions.html#a13bd589bcabdfc073bac5711f76dd2b6a9cbf1cb1b0731fc75926a6930592968a)) |
| ------------------------------------------------------------ |
| CGPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CoroSplitPass](https://llvm.org/doxygen/structllvm_1_1CoroSplitPass.html)(Level != [OptimizationLevel::O0](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a6ca9e4f5478a77fa91fc56e1f1f6ba24))); |
| CGPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CoroAnnotationElidePass](https://llvm.org/doxygen/structllvm_1_1CoroAnnotationElidePass.html)()); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToPostOrderCGSCCPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6383dc1a150ac7cd92979a80681a71af)(std::move(CGPM))); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CoroCleanupPass](https://llvm.org/doxygen/structllvm_1_1CoroCleanupPass.html)()); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([buildModuleOptimizationPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#adf20f88f2a71fd5cd08708b9da72979a)(Level, [ThinOrFullLTOPhase::None](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a6adf97f83acf6453d4a6a4b1070f3754))); |
| [addAnnotationRemarksPass](https://llvm.org/doxygen/PassBuilderPipelines_8cpp.html#a38315765eaec2665ca76556b908a593d)(MPM); |



**End of buildFatLTODefaultPipeline Helper Function**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l01704](#1)

