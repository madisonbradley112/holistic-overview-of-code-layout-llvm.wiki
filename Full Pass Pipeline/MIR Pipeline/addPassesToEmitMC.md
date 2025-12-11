# addPassesToEmitMC

**Adds passes to emit machine code.  [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addPassesToEmitMC.png?raw=true" />

### Details

- [addPassesToGenerateCode](https://llvm.org/doxygen/CodeGenTargetMachineImpl_8cpp.html#addeead06865b9438fa8c2b57eecbe876)(*this, PM, DisableVerify, *MMIWP);

- PM.add([getTarget](https://llvm.org/doxygen/classllvm_1_1TargetMachine.html#adce0da689ac32105fc6b050de94868bf)().[createAsmPrinter](https://llvm.org/doxygen/classllvm_1_1Target.html#af99edadf5e6ea4da9f9d4b92567b8767)(*this, std::move(AsmStreamer)))
- PM.[add](https://llvm.org/doxygen/classllvm_1_1legacy_1_1PassManagerBase.html#a2ce2eacfa52640d3a2feb2d46d561b85)([createFreeMachineFunctionPass](https://llvm.org/doxygen/namespacellvm.html#ae9d23fbb746bdf8ff91b7dcf3b0ed9df)());

**End of addPassesToEmitMC Subpipeline**



## References

[1] [https://llvm.org/doxygen/CodeGenTargetMachineImpl_8cpp_source.html#l00254](#1)

