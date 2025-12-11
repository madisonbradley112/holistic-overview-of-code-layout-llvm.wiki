# addIRPasses

**Helper function to add target-specific passes that facilitate IR -> IR transforms after machine independent optimizations. [[1]](#1)[[2]](#2).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addIRPasses.png?raw=true" />


### Details

- addPass([createAtomicExpandLegacyPass](https://llvm.org/doxygen/namespacellvm.html#adebabb5e491a19ce4466a326d41641e0)());
- addPass([createRISCVZacasABIFixPass](https://llvm.org/doxygen/namespacellvm.html#ae6818edd05d260eb24501133aa7d85b6)());

| Subpipeline: if (getOptLevel() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && [EnableLoopDataPrefetch](https://llvm.org/doxygen/AArch64TargetMachine_8cpp.html#ac4c62565f35006824b9f25fe3ae028cc)) |
| ------------------------------------------------------------ |
| addPass([createLoopDataPrefetchPass](https://llvm.org/doxygen/namespacellvm.html#a7c077d5ecfb6be89f42babfdce5a71d3)()); |
| addPass([createRISCVGatherScatterLoweringPass](https://llvm.org/doxygen/namespacellvm.html#a5a4396fd1c4e96b735f38972d967abbb)()); |
| addPass([createInterleavedAccessPass](https://llvm.org/doxygen/namespacellvm.html#a9eb1bd00fb1d7e33e5f85634b1691e22)()); |
| addPass([createRISCVCodeGenPrepareLegacyPass](https://llvm.org/doxygen/namespacellvm.html#a226f9a1382b3b5c84b9dab44bb6805a2)()); |

| Subpipeline: if (getOptLevel() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && \![EnableLoopDataPrefetch](https://llvm.org/doxygen/AArch64TargetMachine_8cpp.html#ac4c62565f35006824b9f25fe3ae028cc)) |
| ------------------------------------------------------------ |
| addPass([createRISCVGatherScatterLoweringPass](https://llvm.org/doxygen/namespacellvm.html#a5a4396fd1c4e96b735f38972d967abbb)()); |
| addPass([createInterleavedAccessPass](https://llvm.org/doxygen/namespacellvm.html#a9eb1bd00fb1d7e33e5f85634b1691e22)()); |
| addPass([createRISCVCodeGenPrepareLegacyPass](https://llvm.org/doxygen/namespacellvm.html#a226f9a1382b3b5c84b9dab44bb6805a2)()); |

| Subpipeline: if (\![DisableVerify](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a72636f8e2bd44dd56cadc71aac4f5156)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createVerifierPass](https://llvm.org/doxygen/namespacellvm.html#aac2073c3be63cdfc90ca3485173633f6)()); |

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && [DisableLSR](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#af0261437738888dacdb69091296bc08d) && [DisableMergeICmps](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#ae5ce995b824a3550e33c09e50dc40f52))) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createTypeBasedAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#ab35923f3304434cead4dad001f26896f)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createScopedNoAliasAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#a7a16fca97ce49679293a92bfcc6f13b9)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createBasicAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#a8ac0dc169cece30cf84ec09d95236348)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createExpandMemCmpLegacyPass](https://llvm.org/doxygen/namespacellvm.html#a720b461a098860dc3d4091a56bc26462)()); |

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && \![DisableLSR](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#af0261437738888dacdb69091296bc08d) &&[EnableLoopTermFold](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a1d12f56505e14b7444bf5fcf8409af7d) && [DisableMergeICmps](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#ae5ce995b824a3550e33c09e50dc40f52))) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createTypeBasedAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#ab35923f3304434cead4dad001f26896f)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createScopedNoAliasAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#a7a16fca97ce49679293a92bfcc6f13b9)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createBasicAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#a8ac0dc169cece30cf84ec09d95236348)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createCanonicalizeFreezeInLoopsPass](https://llvm.org/doxygen/namespacellvm.html#adfc6583c55e2bfe1911b869cd8861de9)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createLoopStrengthReducePass](https://llvm.org/doxygen/namespacellvm.html#ab5e38bfb20e37867b8f1c51c75a38a0a)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createLoopTermFoldPass](https://llvm.org/doxygen/namespacellvm.html#a4cef8b6434346ea581298e723cf81d76)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createExpandMemCmpLegacyPass](https://llvm.org/doxygen/namespacellvm.html#a720b461a098860dc3d4091a56bc26462)()); |

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && \![DisableLSR](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#af0261437738888dacdb69091296bc08d) && \![EnableLoopTermFold](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a1d12f56505e14b7444bf5fcf8409af7d) && [DisableMergeICmps](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#ae5ce995b824a3550e33c09e50dc40f52))) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createTypeBasedAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#ab35923f3304434cead4dad001f26896f)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createScopedNoAliasAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#a7a16fca97ce49679293a92bfcc6f13b9)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createBasicAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#a8ac0dc169cece30cf84ec09d95236348)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createCanonicalizeFreezeInLoopsPass](https://llvm.org/doxygen/namespacellvm.html#adfc6583c55e2bfe1911b869cd8861de9)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createLoopStrengthReducePass](https://llvm.org/doxygen/namespacellvm.html#ab5e38bfb20e37867b8f1c51c75a38a0a)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createExpandMemCmpLegacyPass](https://llvm.org/doxygen/namespacellvm.html#a720b461a098860dc3d4091a56bc26462)()); |

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && [DisableLSR](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#af0261437738888dacdb69091296bc08d) && \![DisableMergeICmps](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#ae5ce995b824a3550e33c09e50dc40f52))) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createTypeBasedAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#ab35923f3304434cead4dad001f26896f)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createScopedNoAliasAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#a7a16fca97ce49679293a92bfcc6f13b9)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createBasicAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#a8ac0dc169cece30cf84ec09d95236348)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createMergeICmpsLegacyPass](https://llvm.org/doxygen/namespacellvm.html#aa081110964f157cbac7aae94385ef29b)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createExpandMemCmpLegacyPass](https://llvm.org/doxygen/namespacellvm.html#a720b461a098860dc3d4091a56bc26462)()); |

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && \![DisableLSR](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#af0261437738888dacdb69091296bc08d) &&[EnableLoopTermFold](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a1d12f56505e14b7444bf5fcf8409af7d) && [DisableMergeICmps](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#ae5ce995b824a3550e33c09e50dc40f52))) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createTypeBasedAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#ab35923f3304434cead4dad001f26896f)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createScopedNoAliasAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#a7a16fca97ce49679293a92bfcc6f13b9)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createBasicAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#a8ac0dc169cece30cf84ec09d95236348)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createCanonicalizeFreezeInLoopsPass](https://llvm.org/doxygen/namespacellvm.html#adfc6583c55e2bfe1911b869cd8861de9)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createLoopStrengthReducePass](https://llvm.org/doxygen/namespacellvm.html#ab5e38bfb20e37867b8f1c51c75a38a0a)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createLoopTermFoldPass](https://llvm.org/doxygen/namespacellvm.html#a4cef8b6434346ea581298e723cf81d76)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createExpandMemCmpLegacyPass](https://llvm.org/doxygen/namespacellvm.html#a720b461a098860dc3d4091a56bc26462)()); |

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && \![DisableLSR](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#af0261437738888dacdb69091296bc08d) && \![EnableLoopTermFold](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a1d12f56505e14b7444bf5fcf8409af7d) && [DisableMergeICmps](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#ae5ce995b824a3550e33c09e50dc40f52))) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createTypeBasedAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#ab35923f3304434cead4dad001f26896f)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createScopedNoAliasAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#a7a16fca97ce49679293a92bfcc6f13b9)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createBasicAAWrapperPass](https://llvm.org/doxygen/namespacellvm.html#a8ac0dc169cece30cf84ec09d95236348)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createCanonicalizeFreezeInLoopsPass](https://llvm.org/doxygen/namespacellvm.html#adfc6583c55e2bfe1911b869cd8861de9)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createLoopStrengthReducePass](https://llvm.org/doxygen/namespacellvm.html#ab5e38bfb20e37867b8f1c51c75a38a0a)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createExpandMemCmpLegacyPass](https://llvm.org/doxygen/namespacellvm.html#a720b461a098860dc3d4091a56bc26462)()); |

- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[GCLoweringID](https://llvm.org/doxygen/namespacellvm.html#a14e570cceb3bd60c8323f11b2cd22d2c));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[ShadowStackGCLoweringID](https://llvm.org/doxygen/namespacellvm.html#a624227ff042d822fbb790213e9e82e16));

| Subpipeline: if ([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->getTargetTriple().isOSBinFormatMachO() && \![DisableAtExitBasedGlobalDtorLowering](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a1ec2182d411cc891680b677e628afbe7)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createLowerGlobalDtorsLegacyPass](https://llvm.org/doxygen/namespacellvm.html#a003f06f0b890137c75c3b30b1203ec52)()); |

- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createUnreachableBlockEliminationPass](https://llvm.org/doxygen/namespacellvm.html#afc8974caff64726541f6ac3e2ba9a34d)());

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && \![DisableConstantHoisting](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#ab3a92e813bb04060b35c07844158b6ea)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createConstantHoistingPass](https://llvm.org/doxygen/namespacellvm.html#a20cd404d5848ed2897115687638ad66c)()); |

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && \![DisableReplaceWithVecLib](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a412dd9d0ed67856ff755ca2264d3e7b4)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createReplaceWithVeclibLegacyPass](https://llvm.org/doxygen/namespacellvm.html#ac91cbeee06c10bcddbed5c4ad0932a95)()); |

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && \![DisablePartialLibcallInlining](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a60e53a219aa47fbe42d25db8a8347b80)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createPartiallyInlineLibCallsPass](https://llvm.org/doxygen/namespacellvm.html#ad63e4573b9d9dbb985ace8dfa6ad65ec)()); |

- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createPostInlineEntryExitInstrumenterPass](https://llvm.org/doxygen/namespacellvm.html#a2fd509a7b8d02df5cd928c81270bf17d)());
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createScalarizeMaskedMemIntrinLegacyPass](https://llvm.org/doxygen/namespacellvm.html#a3ea9ab9b526cb142204344175bfb6068)());

| Subpipeline: if (\![DisableExpandReductions](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a06cace0c7d26e9dc86c2586a987fe20e)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createExpandReductionsPass](https://llvm.org/doxygen/namespacellvm.html#ab95e31ded844767818c6f35788322d26)()); |

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && \![DisableSelectOptimize](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a7e81429317cf832a7e2367c98629474f)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createSelectOptimizePass](https://llvm.org/doxygen/namespacellvm.html#a2cedf757f360f8a9b439d7ff9dcdd981)()); |

| Subpipeline: if ([EnableGlobalMergeFunc](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#ab836a5e004fbd2222bd8c33855fb261f)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createGlobalMergeFuncPass](https://llvm.org/doxygen/namespacellvm.html#a448e42a3a1fa4f95df7fb46b48261a0d)()); |

| Subpipeline: if ([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->getTargetTriple().isOSWindows()) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createWindowsSecureHotPatchingPass](https://llvm.org/doxygen/namespacellvm.html#aeb62308d3b730c16cd147d7c77a98561)()); |

**End of addIRPasses Helper Function**



## References

[1] [https://llvm.org/doxygen/RISCVTargetMachine_8cpp_source.html#0455](#1)

[2] [https://llvm.org/doxygen/TargetPassConfig_8cpp_source.html#l00831](#2)

