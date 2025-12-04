# addPassesToGenerateCode

**Adds target-specific instruction selection passes.  [[1]](#1).**

### Overview



### Details

- PM.[add](https://llvm.org/doxygen/classllvm_1_1legacy_1_1PassManagerBase.html#a2ce2eacfa52640d3a2feb2d46d561b85)(PassConfig);
- PM.[add](https://llvm.org/doxygen/classllvm_1_1legacy_1_1PassManagerBase.html#a2ce2eacfa52640d3a2feb2d46d561b85)(&MMIWP);
- [invokeGlobalTargetPassConfigCallbacks](https://llvm.org/doxygen/namespacellvm.html#aaffd0d57366628d221f282a4703aab0f)(TM, PM, PassConfig);
- PassConfig->[addISelPasses](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#af5bbe3a77f5ca8c38bb4c24bbd491ff0)()
- PassConfig->[addMachinePasses](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a821092b65a0bd12e6aab341164fd4e93)();
- PassConfig->[setInitialized](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a11c66344e126e4a01ff3205661bb4b21)();

**End of addPassesToGenerateCode Function**



## References

[1] [https://llvm.org/doxygen/CodeGenTargetMachineImpl_8cpp_source.html#l00116](#1)

