# addPreEmitPass2

**Implemented by targets that want to run passes right before emitting machine code. [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addPreEmitPass2.png?raw=true" />


### Details

| Subpipeline: if (TM->getOptLevel() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| addPass([createRISCVMoveMergePass](https://llvm.org/doxygen/namespacellvm.html#a1351236443b144a9ad67fce1f7dea838)()); |
| addPass([createRISCVPushPopOptimizationPass](https://llvm.org/doxygen/namespacellvm.html#a741bd04b6b04abb102a6c13e31c04a5d)()); |

- addPass([createRISCVExpandPseudoPass](https://llvm.org/doxygen/namespacellvm.html#ad41cab08dc876253930a3cac6afde84a)());
- addPass([createRISCVExpandAtomicPseudoPass](https://llvm.org/doxygen/namespacellvm.html#a2bb2ebbd4120567cb1062b5cce764fe2)());

- addPass([createUnpackMachineBundles](https://llvm.org/doxygen/namespacellvm.html#ab628faa2ee8b55120fb6b1545a346bfd)([&\](const [MachineFunction](https://llvm.org/doxygen/classllvm_1_1MachineFunction.html) &MF) {return MF.[getFunction](https://llvm.org/doxygen/classllvm_1_1MachineFunction.html#a977ddce262de45c645be23d951066351)().[getParent](https://llvm.org/doxygen/classllvm_1_1GlobalValue.html#a739b30c811f1eece61b05320ddf44e5b)()->[getModuleFlag](https://llvm.org/doxygen/classllvm_1_1Module.html#afe43fb9222955bdceb316e851056f516)("kcfi");}));

| Subpipeline: if ([EnableCFIInstrInserter](https://llvm.org/doxygen/RISCVTargetMachine_8cpp.html#adffbb913107e3d90d31e49f4f74010ce)) |
| ------------------------------------------------------------ |
| addPass([createCFIInstrInserter](https://llvm.org/doxygen/namespacellvm.html#ae9e60acc3984634b793c42abc419d3e7)()); |

**End of addPreEmitPass2 Helper Function**



## References

[1] [https://llvm.org/doxygen/RISCVTargetMachine_8cpp_source.html#0569](#1)

