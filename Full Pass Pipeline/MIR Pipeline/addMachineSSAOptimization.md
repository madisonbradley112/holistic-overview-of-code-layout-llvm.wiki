# addMachineSSAOptimization

**Adds passes to optimize machine SSA. [[1]](#1)[[2]](#2).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addMachineSSAOptimization.png?raw=true" />


### Details

- addPass([createRISCVVectorPeepholePass](https://llvm.org/doxygen/namespacellvm.html#abc06baa2270331888dd4e68abbd4441c)());
- addPass([createRISCVFoldMemOffsetPass](https://llvm.org/doxygen/namespacellvm.html#a12566f0a5a500bc1f3f94a80a7be226c)());

- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[EarlyTailDuplicateLegacyID](https://llvm.org/doxygen/namespacellvm.html#ab82e9cd8759ab1db940ed0389c68d920));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[OptimizePHIsLegacyID](https://llvm.org/doxygen/namespacellvm.html#a7dd8f9c0f0e4e56dfa9c1038235e35eb));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[StackColoringLegacyID](https://llvm.org/doxygen/namespacellvm.html#ac0e496ce1c3c373c5737a6d9d2c84237));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[LocalStackSlotAllocationID](https://llvm.org/doxygen/namespacellvm.html#adfe6b8951666ab7bb35ee3ca5a078937));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[DeadMachineInstructionElimID](https://llvm.org/doxygen/namespacellvm.html#af84508d5d676c86da43af3573b6297ea));
- [addILPOpts](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a3c584af6befa438063622f975dc8386a)();
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[EarlyMachineLICMID](https://llvm.org/doxygen/namespacellvm.html#a08efde8583f615980c38b4e29760fae8));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[MachineCSELegacyID](https://llvm.org/doxygen/namespacellvm.html#ab243cd86bbcb539fad948485fad842fc));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[MachineSinkingLegacyID](https://llvm.org/doxygen/namespacellvm.html#ad38857eed79f05a8ef6ac4f1ff31d95f));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[PeepholeOptimizerLegacyID](https://llvm.org/doxygen/namespacellvm.html#a5233e3ce01bdfffee235d5d772b014dd));
- [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[DeadMachineInstructionElimID](https://llvm.org/doxygen/namespacellvm.html#af84508d5d676c86da43af3573b6297ea));

| Subpipeline: if (TM->getTargetTriple().isRISCV64())          |
| ------------------------------------------------------------ |
| addPass([createRISCVOptWInstrsPass](https://llvm.org/doxygen/namespacellvm.html#a9caa87fec78d097d9c193f174f45f903)()); |

**End of addMachineSSAOptimization Helper Function**



## References

[1] [https://llvm.org/doxygen/RISCVTargetMachine_8cpp_source.html#0592](#1)

[2] [https://llvm.org/doxygen/TargetPassConfig_8cpp_source.html#l01312](#2)



