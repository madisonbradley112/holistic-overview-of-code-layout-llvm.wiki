# addBlockPlacement

**Adds block placement passes [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addBlockPlacement.png?raw=true" />

### Details

- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[GCMachineCodeAnalysisID](https://llvm.org/doxygen/namespacellvm.html#a0a2ab38835f6c913bad8784f1b4670fb));

| Subpipeline: if ([EnableFSDiscriminator](https://llvm.org/doxygen/namespacellvm.html#a28be9a789eb4bdf4e5e8a3101f177b80) && !(!ProfileFile.empty() && \![DisableLayoutFSProfileLoader](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#ad9f9751dfb368fdd6db8d296f6b9cb2a))) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createMIRAddFSDiscriminatorsPass](https://llvm.org/doxygen/namespacellvm.html#a67a6a70e36ccf856470cfbe4a06e489d)([sampleprof::FSDiscriminatorPass::Pass2](https://llvm.org/doxygen/namespacellvm_1_1sampleprof.html#a702f69807459cc25db5754a5f179d3fca3c638985cb838784ad418f440c5cfa88))); |

| Subpipeline: if ([EnableFSDiscriminator](https://llvm.org/doxygen/namespacellvm.html#a28be9a789eb4bdf4e5e8a3101f177b80) && (!ProfileFile.empty() && \![DisableLayoutFSProfileLoader](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#ad9f9751dfb368fdd6db8d296f6b9cb2a))) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createMIRAddFSDiscriminatorsPass](https://llvm.org/doxygen/namespacellvm.html#a67a6a70e36ccf856470cfbe4a06e489d)([sampleprof::FSDiscriminatorPass::Pass2](https://llvm.org/doxygen/namespacellvm_1_1sampleprof.html#a702f69807459cc25db5754a5f179d3fca3c638985cb838784ad418f440c5cfa88))); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createMIRProfileLoaderPass](https://llvm.org/doxygen/namespacellvm.html#aaa0783cf44588fd870d3d8dbc7cc7dcc)(ProfileFile, [getFSRemappingFile](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a377b60f1ad7bd50ebecab462d9258896)([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df)), [sampleprof::FSDiscriminatorPass::Pass2](https://llvm.org/doxygen/namespacellvm_1_1sampleprof.html#a702f69807459cc25db5754a5f179d3fca3c638985cb838784ad418f440c5cfa88), nullptr)); |

- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[MachineBlockPlacementID](https://llvm.org/doxygen/namespacellvm.html#adc14e69cab3ee0a21fdfdd40632b7ee1))

| Subpipeline: if ([addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[MachineBlockPlacementID](https://llvm.org/doxygen/namespacellvm.html#adc14e69cab3ee0a21fdfdd40632b7ee1)) && ([EnableBlockPlacementStats](https://llvm.org/doxygen/TargetPassConfig_8cpp.html#a2b85a59ddb4b9d2442a91103206e99a8))) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[MachineBlockPlacementStatsID](https://llvm.org/doxygen/namespacellvm.html#aed6261eb88354cb0f52273e9fdcce729)); |

**End of addBlockPlacement Helper Function**



## References

[1] [https://llvm.org/doxygen/TargetPassConfig_8cpp_source.html#l01556](#1)

