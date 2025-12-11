# addMachinePasses

**Helper function to add target-independent post instruction selection codegen passes. [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addMachinePasses.png?raw=true" />


### Details

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| [addMachineSSAOptimization](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a8e1dc65c445136e2e59dbee92ccd5f7d)(); |

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() == [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[LocalStackSlotAllocationID](https://llvm.org/doxygen/namespacellvm.html#adfe6b8951666ab7bb35ee3ca5a078937)); |

| Subpipeline: if ([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->Options.EnableIPRA) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createRegUsageInfoPropPass](https://llvm.org/doxygen/namespacellvm.html#ad598310bf2661b8595f3b2940f4961d1)()); |

- [addPreRegAlloc](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a98b60968916a58d607a698a7655cfbb2)();

| Subpipeline: if ([EnableFSDiscriminator](https://llvm.org/doxygen/namespacellvm.html#a28be9a789eb4bdf4e5e8a3101f177b80)&& (\!ProfileFile.empty() && \![DisableRAFSProfileLoader](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a754b4f2d62c2cb8a9a172e08e3556bdd))) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createMIRAddFSDiscriminatorsPass](https://llvm.org/doxygen/namespacellvm.html#a67a6a70e36ccf856470cfbe4a06e489d)([sampleprof::FSDiscriminatorPass::Pass1](https://llvm.org/doxygen/namespacellvm_1_1sampleprof.html#a702f69807459cc25db5754a5f179d3fcace32085fe6ce312e1c9cbd47be81e1dd))); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createMIRProfileLoaderPass](https://llvm.org/doxygen/namespacellvm.html#aaa0783cf44588fd870d3d8dbc7cc7dcc)(ProfileFile, [getFSRemappingFile](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a377b60f1ad7bd50ebecab462d9258896)([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)),[sampleprof::FSDiscriminatorPass::Pass1](https://llvm.org/doxygen/namespacellvm_1_1sampleprof.html#a702f69807459cc25db5754a5f179d3fcace32085fe6ce312e1c9cbd47be81e1dd),nullptr)); |

| Subpipeline: if ([EnableFSDiscriminator](https://llvm.org/doxygen/namespacellvm.html#a28be9a789eb4bdf4e5e8a3101f177b80)&& !(\!ProfileFile.empty() && \![DisableRAFSProfileLoader](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a754b4f2d62c2cb8a9a172e08e3556bdd)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createMIRAddFSDiscriminatorsPass](https://llvm.org/doxygen/namespacellvm.html#a67a6a70e36ccf856470cfbe4a06e489d)([sampleprof::FSDiscriminatorPass::Pass1](https://llvm.org/doxygen/namespacellvm_1_1sampleprof.html#a702f69807459cc25db5754a5f179d3fcace32085fe6ce312e1c9cbd47be81e1dd))); |

| Subpipeline: if ([getOptimizeRegAlloc](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a6e1fdfe760cddafee7d4a7bd4fe9bf1e)()) |
| ------------------------------------------------------------ |
| [addOptimizedRegAlloc](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a6481662c2fc1eb7d95b5a32939e24b94)(); |

| Subpipeline: if (\![getOptimizeRegAlloc](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a6e1fdfe760cddafee7d4a7bd4fe9bf1e)()) |
| ------------------------------------------------------------ |
| [addFastRegAlloc](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a8473cd921ce0dee1a2b3b0ab484708cc)(); |

- [addPostRegAlloc](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a40a9d9de0a8ca42af17c54cf1272fd11)();
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[RemoveRedundantDebugValuesID](https://llvm.org/doxygen/namespacellvm.html#a8a14ea158a84ff06d504fad118e75917));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[FixupStatepointCallerSavedID](https://llvm.org/doxygen/namespacellvm.html#a2ed4037cc64bb5980d662d7eea0a78c6));

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[PostRAMachineSinkingID](https://llvm.org/doxygen/namespacellvm.html#a8d5462b10402ee83291fda8b0b74f437)); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[ShrinkWrapID](https://llvm.org/doxygen/namespacellvm.html#a6bfbf70fac2ed039c8bd6b3b0d168117)); |

| Subpipeline: if (\![isPassSubstitutedOrOverridden](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#abbdfb7c510cf5e39fa2d7a5c7d83b8f1)(&[PrologEpilogCodeInserterID](https://llvm.org/doxygen/namespacellvm.html#a54f54c42fcbebfb3d7e6bc1b5807e47c))) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createPrologEpilogInserterPass](https://llvm.org/doxygen/namespacellvm.html#a32c02fb6e59b5cf99cfb63e696ec3145)()); |

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| [addMachineLateOptimization](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a81f8ace18b246f97ea5f682a5ea5efa8)(); |

- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[ExpandPostRAPseudosID](https://llvm.org/doxygen/namespacellvm.html#a3669a762162096d017a5e8ac627c5132));
- [addPreSched2](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a396b63f41d492a58e79af00dbacf098e)();

| Subpipeline: if ([EnableImplicitNullChecks](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a06d21654b247d5eeed228cb34f7e5d43)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[ImplicitNullChecksID](https://llvm.org/doxygen/namespacellvm.html#a6734439a74881c51d641338d1abbec33)); |

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && \![TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->targetSchedulesPostRAScheduling() && [MISchedPostRA](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#ae36047825707739faa5a23dc3e7a8953)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[PostMachineSchedulerID](https://llvm.org/doxygen/namespacellvm.html#a51a34bf4ca8119bdeb89ffc48c5d4783)); |

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && \![TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->targetSchedulesPostRAScheduling() && \![MISchedPostRA](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#ae36047825707739faa5a23dc3e7a8953)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[PostRASchedulerID](https://llvm.org/doxygen/namespacellvm.html#a3f5fd09bcdb3ea958016747ab1e9f4f7)); |

- [addGCPasses](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#adb17e87e14c5ade1a1653f0e87ab7c9b)();

| Subpipeline: if ([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| [addBlockPlacement](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4f011091f5fa9e924c851251a4293a20)(); |

- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[FEntryInserterID](https://llvm.org/doxygen/namespacellvm.html#a1012d088c71780696220730370b8ed21));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[XRayInstrumentationID](https://llvm.org/doxygen/namespacellvm.html#a7d764e783f759dfe747d39c307d4ea56));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[PatchableFunctionID](https://llvm.org/doxygen/namespacellvm.html#a3ddae16561e646c4cbadec7e4fb5308b));
- [addPreEmitPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a665aaee703109520c639696e02283bb8)();

| Subpipeline: if ([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->Options.EnableIPRA) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createRegUsageInfoCollector](https://llvm.org/doxygen/namespacellvm.html#a744f078e366d18e3e72c93226b305dec)()); |

- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[FuncletLayoutID](https://llvm.org/doxygen/namespacellvm.html#a85d339220c3769c26cc027fe4cc4dfee));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[RemoveLoadsIntoFakeUsesID](https://llvm.org/doxygen/namespacellvm.html#a40e93d6a1c6ab9b6b1b7ba3a391336cf));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[StackMapLivenessID](https://llvm.org/doxygen/namespacellvm.html#a805432189f97152d1899d08945204faa));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[LiveDebugValuesID](https://llvm.org/doxygen/namespacellvm.html#a532b041efe66edbeceeb4d90628974d2));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[MachineSanitizerBinaryMetadataID](https://llvm.org/doxygen/namespacellvm.html#a4771973fc860a40108d866ea871c2336));

| Subpipeline: if ([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->Options.EnableMachineOutliner && [getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && [EnableMachineOutliner](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a2ed032c069891c73f004ee4841d6ac58) != [RunOutliner::NeverOutline](https://llvm.org/doxygen/namespacellvm.html#ad16d2d781480402236239b1a788d96c2a195096192885c0c4a0ee1a4d8d0712bc)) && ([EnableMachineOutliner](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a2ed032c069891c73f004ee4841d6ac58) != [RunOutliner::TargetDefault](https://llvm.org/doxygen/namespacellvm.html#ad16d2d781480402236239b1a788d96c2aaa6aa8cb92fe28f639cc887e318aed88) \|\| [TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->Options.SupportsDefaultOutlining) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createMachineOutlinerPass](https://llvm.org/doxygen/namespacellvm.html#a9535ab5ed5101d6ec6ff206655bb5a63)([EnableMachineOutliner](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a2ed032c069891c73f004ee4841d6ac58))); |

| Subpipeline: if ([GCEmptyBlocks](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#ab06dbeeeecd4faac66a1476f67e5a256)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([llvm::createGCEmptyBasicBlocksPass](https://llvm.org/doxygen/namespacellvm.html#a4d2f9aa27b28b7505f923b49dc6c6bcd)()); |

| Subpipeline: if ([EnableFSDiscriminator](https://llvm.org/doxygen/namespacellvm.html#a28be9a789eb4bdf4e5e8a3101f177b80)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createMIRAddFSDiscriminatorsPass](https://llvm.org/doxygen/namespacellvm.html#a67a6a70e36ccf856470cfbe4a06e489d)([sampleprof::FSDiscriminatorPass::PassLast](https://llvm.org/doxygen/namespacellvm_1_1sampleprof.html#a702f69807459cc25db5754a5f179d3fca1834780943e50184c1e1555ab70a85da))); |

| Subpipeline: if (([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->Options.EnableMachineFunctionSplitter \|\| [EnableMachineFunctionSplitter](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a416aab325bbbf945515a41696363f511) \|\| [SplitStaticData](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a89a5027ab1515cef6c0779b6db4adef1) \|\| [TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->Options.EnableStaticDataPartitioning) && (!ProfileFile.empty() && [EnableFSDiscriminator](https://llvm.org/doxygen/namespacellvm.html#a28be9a789eb4bdf4e5e8a3101f177b80))) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createMIRProfileLoaderPass](https://llvm.org/doxygen/namespacellvm.html#aaa0783cf44588fd870d3d8dbc7cc7dcc)(ProfileFile, [getFSRemappingFile](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a377b60f1ad7bd50ebecab462d9258896)([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)),[sampleprof::FSDiscriminatorPass::PassLast](https://llvm.org/doxygen/namespacellvm_1_1sampleprof.html#a702f69807459cc25db5754a5f179d3fca1834780943e50184c1e1555ab70a85da), nullptr)); |

| Subpipeline: if ([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->Options.EnableMachineFunctionSplitter \|\| [EnableMachineFunctionSplitter](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a416aab325bbbf945515a41696363f511)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createMachineFunctionSplitterPass](https://llvm.org/doxygen/namespacellvm.html#a5a026faf0f08753652fedd32082a1b33)()); |

| Subpipeline: if ([SplitStaticData](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a89a5027ab1515cef6c0779b6db4adef1) \|\| [TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->Options.EnableStaticDataPartitioning) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createStaticDataSplitterPass](https://llvm.org/doxygen/namespacellvm.html#a68ad1b5e27d726649d23aa751345e4fc)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createStaticDataAnnotatorPass](https://llvm.org/doxygen/namespacellvm.html#a849a5256d7a89b40043267b32c016c11)()); |

| Subpipeline: if (([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->getBBSectionsType() != [llvm::BasicBlockSection::None](https://llvm.org/doxygen/namespacellvm.html#acefe92adee8725ad904c7c43649790e8a6adf97f83acf6453d4a6a4b1070f3754) \|\| [TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->Options.BBAddrMap) && ([EmitBBHash](https://llvm.org/doxygen/AsmPrinter_8cpp.html#a15fadf26b3f724e4b8bab2504296bbf9)) && ([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->getBBSectionsType() == [llvm::BasicBlockSection::List](https://llvm.org/doxygen/namespacellvm.html#acefe92adee8725ad904c7c43649790e8a4ee29ca12c7d126654bd0e5275de6135))) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([llvm::createMachineBlockHashInfoPass](https://llvm.org/doxygen/namespacellvm.html#ab7d2ed1cd0997d17bf21ab861f3d77f6)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([llvm::createBasicBlockSectionsProfileReaderWrapperPass](https://llvm.org/doxygen/namespacellvm.html#a5de615b0d67e5c48186eb2cf19315948)([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->getBBSectionsFuncListBuf())); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([llvm::createBasicBlockPathCloningPass](https://llvm.org/doxygen/namespacellvm.html#abf9fa9523db2529d084dd73d4171c81c)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([llvm::createBasicBlockSectionsPass](https://llvm.org/doxygen/namespacellvm.html#a2faa277005be0bd935477313247f9a6b)()); |

| Subpipeline: if (([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->getBBSectionsType() != [llvm::BasicBlockSection::None](https://llvm.org/doxygen/namespacellvm.html#acefe92adee8725ad904c7c43649790e8a6adf97f83acf6453d4a6a4b1070f3754) \|\| [TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->Options.BBAddrMap) && (\![EmitBBHash](https://llvm.org/doxygen/AsmPrinter_8cpp.html#a15fadf26b3f724e4b8bab2504296bbf9)) && ([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->getBBSectionsType() == [llvm::BasicBlockSection::List](https://llvm.org/doxygen/namespacellvm.html#acefe92adee8725ad904c7c43649790e8a4ee29ca12c7d126654bd0e5275de6135))) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([llvm::createBasicBlockSectionsProfileReaderWrapperPass](https://llvm.org/doxygen/namespacellvm.html#a5de615b0d67e5c48186eb2cf19315948)([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->getBBSectionsFuncListBuf())); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([llvm::createBasicBlockPathCloningPass](https://llvm.org/doxygen/namespacellvm.html#abf9fa9523db2529d084dd73d4171c81c)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([llvm::createBasicBlockSectionsPass](https://llvm.org/doxygen/namespacellvm.html#a2faa277005be0bd935477313247f9a6b)()); |

| Subpipeline: if (([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->getBBSectionsType() != [llvm::BasicBlockSection::None](https://llvm.org/doxygen/namespacellvm.html#acefe92adee8725ad904c7c43649790e8a6adf97f83acf6453d4a6a4b1070f3754) \|\| [TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->Options.BBAddrMap) && (\![EmitBBHash](https://llvm.org/doxygen/AsmPrinter_8cpp.html#a15fadf26b3f724e4b8bab2504296bbf9)) && (\![TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->getBBSectionsType() == [llvm::BasicBlockSection::List](https://llvm.org/doxygen/namespacellvm.html#acefe92adee8725ad904c7c43649790e8a4ee29ca12c7d126654bd0e5275de6135))) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([llvm::createBasicBlockSectionsPass](https://llvm.org/doxygen/namespacellvm.html#a2faa277005be0bd935477313247f9a6b)()); |

- [addPostBBSections](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a5aeb9c9452a258f29602a622d8c32159)();

| Subpipeline: if (\![DisableCFIFixup](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a85ee863797dd338d939c22158b0fa790) && [TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)->Options.EnableCFIFixup) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createCFIFixup](https://llvm.org/doxygen/namespacellvm.html#a02a14f4e75715544ea1276980bfb0202)()); |

- PM->add([createStackFrameLayoutAnalysisPass](https://llvm.org/doxygen/namespacellvm.html#a430c4b2934a6fefb10167898086cc46f)());
- [addPreEmitPass2](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a130fc317a7f99762484a1fcc544a13d6)();

**End of addMachinePasses Helper Function**



## References

[1] [https://llvm.org/doxygen/TargetPassConfig_8cpp_source.html#l01121](#1)

