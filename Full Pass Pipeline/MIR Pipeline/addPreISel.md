# addPreISel

**Helper function to add passes required before instruction selection. [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addPreISel.png?raw=true" />


### Details

| Subpipeline: if (TM->getOptLevel() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| addPass([createRISCVPromoteConstantPass](https://llvm.org/doxygen/namespacellvm.html#ab9f4c785542ea117adc33afd67d3f63c)()); |
| addPass([createBarrierNoopPass](https://llvm.org/doxygen/namespacellvm.html#aaa0546121ccb6a6f3638d0d692dbb5f8)()); |

| Subpipeline: if ((TM->getOptLevel() != [CodeGenOptLevel::None](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a6adf97f83acf6453d4a6a4b1070f3754) && [EnableGlobalMerge](https://llvm.org/doxygen/GlobalMerge_8cpp.html#ac8d706cc05787b7897af799445df6ab4) == [cl::BOU_UNSET](https://llvm.org/doxygen/namespacellvm_1_1cl.html#a9241f2e42b7587b123c885d7a659ad44aa5bd521ebe67ddf0e90f1a9e540a6d43)) \|\| [EnableGlobalMerge](https://llvm.org/doxygen/GlobalMerge_8cpp.html#ac8d706cc05787b7897af799445df6ab4) == [cl::BOU_TRUE](https://llvm.org/doxygen/namespacellvm_1_1cl.html#a9241f2e42b7587b123c885d7a659ad44ad7c4bd83c337c86d34f6c2d8eba1e736)) |
| ------------------------------------------------------------ |
| addPass([createGlobalMergePass](https://llvm.org/doxygen/namespacellvm.html#a2ef9505eeb810d439c7239e86eca8716)(TM, /* MaxOffset */ 2047, /* OnlyOptimizeForSize */ false,/* MergeExternalByDefault */ true)); |

**End of addPreISel Helper Function**



## References

[1] [https://llvm.org/doxygen/RISCVTargetMachine_8cpp_source.html#0471](#1)

