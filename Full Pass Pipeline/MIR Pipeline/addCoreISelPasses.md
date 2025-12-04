# addCoreISelPasses

**Adds target-specific instruction selection passes needed to go from IR to MIR representation. Includes target specific optimizations  [[1]](#1).**

### Overview




### Details

| Subpipeline: if (Selector == SelectorType::GlobalISel)       |
| ------------------------------------------------------------ |
| [addIRTranslator](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ae18572087fbbf5559209d1955a695414)() |

- [addPreLegalizeMachineIR](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a116fcd2bc76f47e302b91dd97fe05df2)();
- [addLegalizeMachineIR](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a8536363af4f2d54c8ca24ed40356d8ac)();
- [addPreRegBankSelect](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a72148ea655b1d8e7bac6b30e5176087b)();
- [addRegBankSelect](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a7ccc177a6bc36d3da5be261ea17a759c)();
- [addPreGlobalInstructionSelect](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a8422cb8971232603df45a71ff8ea42ad)();
- [addGlobalInstructionSelect](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a97fc078abebbca21651a9ef97dd1cd1c)()

| Subpipeline: if (Selector == SelectorType::GlobalISel)       |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createResetMachineFunctionPass](https://llvm.org/doxygen/namespacellvm.html#a786b8357f3386b5ee99d809c03686434)([reportDiagnosticWhenGlobalISelFallback](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a772aa45f3588aedf65142672551a4798)(), [isGlobalISelAbortEnabled](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a666c13c65a48d84e24fd2216d6ffb299)())); |

| Subpipeline: (Selector != SelectorType::GlobalISel \|\| \![isGlobalISelAbortEnabled](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a666c13c65a48d84e24fd2216d6ffb299)()) |
| ------------------------------------------------------------ |
| [addInstSelector](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a45c2bcfa7777e420dc7c979b639afaf9)(); |

- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[FinalizeISelID](https://llvm.org/doxygen/namespacellvm.html#ad12f45cb1b19922a96e91fe6a9621ebf));
- [printAndVerify](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a1f3df08c5aaa70199bcbe47963f77ac6)("After Instruction Selection");

**End of addCoreISelPasses Subpipeline**



## References

[1] [https://llvm.org/doxygen/TargetPassConfig_8cpp_source.html#l00992](#1)

