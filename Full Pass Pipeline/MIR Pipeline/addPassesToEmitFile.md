# addPassesToEmitFile

**Adds passes to emit a file.  [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addPassesToEmitFile.png?raw=true" />

### Details

- [addPassesToGenerateCode](https://llvm.org/doxygen/CodeGenTargetMachineImpl_8cpp.html#addeead06865b9438fa8c2b57eecbe876)(*this, PM, DisableVerify, *MMIWP);

| Subpipeline: if ([TargetPassConfig::willCompleteCodeGenPipeline](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ad0db8596710a5666b67e513da0d9b415)()) |
| ------------------------------------------------------------ |
| [addAsmPrinter](https://llvm.org/doxygen/classllvm_1_1CodeGenTargetMachineImpl.html#acf14ffe7608cbfcc75f2858e0eaa38e7)(PM, Out, DwoOut, FileType, MMIWP->[getMMI](https://llvm.org/doxygen/classllvm_1_1MachineModuleInfoWrapperPass.html#ad007b7bc4433582715cfd375e3889042)().[getContext](https://llvm.org/doxygen/classllvm_1_1MachineModuleInfo.html#a51904840e3bcc15ef2b99a101e972b02)()) |

| Subpipeline: if (\![TargetPassConfig::willCompleteCodeGenPipeline](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ad0db8596710a5666b67e513da0d9b415)() && (FileType != [CodeGenFileType::Null](https://llvm.org/doxygen/namespacellvm.html#a73b761f8d40500a5a28889569526b260abbb93ef26e3c101ff11cdd21cab08a94))) |
| ------------------------------------------------------------ |
| PM.[add](https://llvm.org/doxygen/classllvm_1_1legacy_1_1PassManagerBase.html#a2ce2eacfa52640d3a2feb2d46d561b85)([createPrintMIRPass](https://llvm.org/doxygen/namespacellvm.html#a2004a20ea85cdc873d28984bc245fc86)(Out)); |

- PM.[add](https://llvm.org/doxygen/classllvm_1_1legacy_1_1PassManagerBase.html#a2ce2eacfa52640d3a2feb2d46d561b85)([createFreeMachineFunctionPass](https://llvm.org/doxygen/namespacellvm.html#ae9d23fbb746bdf8ff91b7dcf3b0ed9df)());

**End of addPassesToEmitFile Subpipeline**



## References

[1] [https://llvm.org/doxygen/CodeGenTargetMachineImpl_8cpp_source.html#l00224](#1)

