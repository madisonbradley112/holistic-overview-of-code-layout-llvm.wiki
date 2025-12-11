# addPreSched2

**Allows targets to add passes that should be run after prolog-epilog insertion and before instruction scheduling [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addPreSched2.png?raw=true" />

### Details

- addPass([createRISCVPostRAExpandPseudoPass](https://llvm.org/doxygen/namespacellvm.html#a2c8bc915c574473cf5c362d32e7ff9f7)());
- addPass([createKCFIPass](https://llvm.org/doxygen/namespacellvm.html#a7647f86ce7db39f6024e16d41a1650ed)());

| Subpipeline: if (TM->getOptLevel() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| addPass([createRISCVLoadStoreOptPass](https://llvm.org/doxygen/namespacellvm.html#a02e8ff50a5a0d8d08d2b0c0eff884716)()); |

**End of addPreSched2 Helper Function**



## References

[1] [https://llvm.org/doxygen/RISCVTargetMachine_8cpp_source.html#0541](#1)

