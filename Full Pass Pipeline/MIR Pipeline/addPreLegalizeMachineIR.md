# addPreLegalizeMachineIR

**Adds passes that pre-legalize machine IR. [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addPreLegalizeMachineIR.png?raw=true" />


### Details

| Subpipeline: if (getOptLevel() == [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| addPass([createRISCVO0PreLegalizerCombiner](https://llvm.org/doxygen/namespacellvm.html#a8e7d930480a1df21a219d6cd2c5ff68f)()); |

| Subpipeline: if (getOptLevel() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| addPass([createRISCVPreLegalizerCombiner](https://llvm.org/doxygen/namespacellvm.html#a854f3ae37e5451b511fe3300368c9f42)()); |

**End of addPreLegalizeMachineIR Helper Function**



## References

[1] [https://llvm.org/doxygen/RISCVTargetMachine_8cpp_source.html#0513](#1)

