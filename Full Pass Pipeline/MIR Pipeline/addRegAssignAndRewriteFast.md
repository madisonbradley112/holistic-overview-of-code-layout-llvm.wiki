# addRegAssignAndRewriteFast

**Adds main register allocation passes that do allocation and rewriting (for fast allocation) [[1]](#1)[[2]](#2).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addRegAssignAndRewriteFast.png?raw=true" />


### Details

- addPass(createRVVRegAllocPass(false));
- addPass([createRISCVInsertVSETVLIPass](https://llvm.org/doxygen/namespacellvm.html#a8db2e8ba2cd1e93d428ad49f96a1e18e)());

| Subpipeline: if (TM->getOptLevel() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && [EnableRISCVDeadRegisterElimination](https://llvm.org/doxygen/RISCVTargetMachine_8cpp.html#ad5a25b7fe48b8b374934eb52663cd87f)) |
| ------------------------------------------------------------ |
| addPass([createRISCVDeadRegisterDefinitionsPass](https://llvm.org/doxygen/namespacellvm.html#a502b0ddd7fb7e5927d923ce924e872e3)()); |

- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createRegAllocPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a521c0fd2e8307b5b136c2e8b984a9316)(false));
- [addPostFastRegAllocRewrite](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ae6878faf7ed82b257750f9c0f21094b2)();

**End of addRegAssignAndRewriteFast Helper Function**



## References

[1] [https://llvm.org/doxygen/RISCVTargetMachine_8cpp_source.html#0436](#1)

[2] [https://llvm.org/doxygen/TargetPassConfig_8cpp_source.html#l01420](#2)

