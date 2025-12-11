# addPassesToGenerateCode

**Adds target-specific instruction selection passes.  [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addPassesToGenerateCode.png?raw=true" />

### Details

- [invokeGlobalTargetPassConfigCallbacks](https://llvm.org/doxygen/namespacellvm.html#aaffd0d57366628d221f282a4703aab0f)(TM, PM, PassConfig);
- PassConfig->[addISelPasses](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#af5bbe3a77f5ca8c38bb4c24bbd491ff0)()
- PassConfig->[addMachinePasses](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a821092b65a0bd12e6aab341164fd4e93)();

**End of addPassesToGenerateCode Function**



## References

[1] [https://llvm.org/doxygen/CodeGenTargetMachineImpl_8cpp_source.html#l00116](#1)

