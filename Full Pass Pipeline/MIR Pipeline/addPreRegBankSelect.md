# addPreRegBankSelect

**Adds passes to be run immediately before register bank selection [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addPreRegBankSelect.png?raw=true" />


### Details

| if (getOptLevel() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| addPass([createRISCVPostLegalizerCombiner](https://llvm.org/doxygen/namespacellvm.html#a6023c3ff256cbefb10ccd77714c90be2)()); |

**End of addPreRegBankSelect Helper Function**



## References

[1] [https://llvm.org/doxygen/RISCVTargetMachine_8cpp_source.html#0526](#1)

